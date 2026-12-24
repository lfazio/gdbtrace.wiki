La vue RTOS montre les tâches de FreeRTOS, RIOT, ThreadX et Zephyr sans rien ajouter au firmware. Une tâche suspendue s'y suit comme la tâche courante : registres, pile, locales, pas à pas. La vue Temps des tâches mesure le temps de chacune, à condition que le firmware signale ses changements de tâche. La vue Threads montre les threads d'un programme de l'hôte.

## Vue RTOS

Elle s'active quand un RTOS est lié dans l'ELF ; `--os` (ou la clé `os` d'une configuration) le fixe. Elle lit les structures du noyau en mémoire, d'après leur disposition lue une fois dans le DWARF, et marche avec QEMU, OpenOCD ou un autre serveur.

| RTOS | `--os` | À mettre dans le firmware |
| --- | --- | --- |
| FreeRTOS | `freertos` | rien ; conseillé : `configUSE_TRACE_FACILITY 1`, `configRECORD_STACK_HIGH_ADDRESS 1`, `configCHECK_FOR_STACK_OVERFLOW 2`, `configQUEUE_REGISTRY_SIZE` > 0 (objets du noyau), `configGENERATE_RUN_TIME_STATS 1` (% CPU) |
| RIOT | `riot` | `DEVELHELP` (noms, bornes et remplissage des piles) ; `core_mutex_priority_inheritance` pour le détenteur d'un mutex |
| ThreadX | `threadx` | rien (piles remplies de 0xEF, sauf avec `TX_DISABLE_STACK_FILLING`) |
| Zephyr | `zephyr` | `CONFIG_THREAD_MONITOR` (liste des threads ; sans lui, la vue le dit), `CONFIG_THREAD_NAME`, `CONFIG_THREAD_STACK_INFO`, `CONFIG_INIT_STACKS` |

- **Tâches** : état, priorité (et priorité de base en cas d'héritage par mutex), pile utilisée sur sa taille, octets jamais utilisés (ligne rouge au-delà de 90 %), % CPU (FreeRTOS), objet attendu. La tâche courante est en gras et rappelée dans la barre d'état.
- **Débordement de pile** : moins de 16 octets encore au motif de remplissage au fond de la pile, ou un SP hors de la pile. La ligne passe en rouge vif et la colonne Attend dit « DÉBORDEMENT DE PILE » avec la raison ; la barre d'état et la console le disent une fois par tâche.
- **Objets du noyau** : queues, mutex (avec leur détenteur), sémaphores, tâches en attente ; selon le RTOS, files de messages (RIOT, Zephyr), drapeaux d'événements et pools (ThreadX).
- **Double-clic** (cible arrêtée) : la tâche est suivie, voir ci-dessous.
- **Clic droit** : Suivre cette tâche, Revenir au cœur, Contexte dans une fenêtre (registres et pile d'appels de la tâche, sans toucher aux autres vues), Go jusqu'à sa reprise, Breakpoint, cette tâche seulement….
- **En marche** : la vue se rafraîchit par le canal mémoire. Une lecture faite pendant un changement de contexte est détectée et relancée.

Contexte des tâches, éprouvé sous QEMU : FreeRTOS (Cortex-M0, M3, M4F), ThreadX et Zephyr (M3, M4F), RIOT (M0 ; contexte FPU sur une mémoire synthétique) ; FreeRTOS aussi sur les cartes de test (M0, M4F, M7, M55). Ports FreeRTOS : ARM_CM3, ARM_CM4F, ARM_CM7, ARM_CM0, et les ports ARMv8-M sans TrustZone (ARM_CM33_NTZ, ARM_CM55_NTZ) ; depuis V11.3, le port ARM_CM0 range sur la pile EXC_RETURN, puis r4-r11, et les ports ARMv8-M PSPLIM, EXC_RETURN, r4-r11, puis s16-s31 pour une tâche à contexte FPU : GdbTrace reconnaît ces cadres (symbole `vRestoreContextOfFirstTask`, d'après le cœur : Cortex-M0/M0+ ou ARMv8-M). Avant, le contexte d'une tâche suspendue d'un port ARMv8-M (N6, RP2350) était lu comme celui d'ARM_CM3, donc faux.

## Suivre une tâche

gdb ne connaît que le cœur. Pour montrer une tâche suspendue comme si elle tournait, GdbTrace écrit dans le cœur arrêté les registres que le RTOS a rangés sur sa pile. Les vues Registres, Pile, Source, Désassemblage et Watch, ainsi que la console, portent alors sur elle :

- la pile d'appels est la sienne ; la frame choisie est la première de son code, hors du noyau ; les locales de chaque frame se lisent ;
- registres flottants compris, pour une tâche qui s'est servie de la FPU : s16-s31 rangés par le RTOS, s0-s15 et FPSCR du cadre matériel étendu ;
- l'en-tête des vues Registres et Pile, la barre d'état (« Suivie : worker ») et la ligne marquée dans la vue RTOS le rappellent ;
- les registres sont en lecture seule : revenir au cœur pour en écrire un.

Les registres réels du cœur sont gardés. Ils sont remis avant toute reprise (Go, pas, reset, programmation, appel de fonction sur la cible, déconnexion), puis pc et sp sont relus : un écart refuse la reprise. Le suivi tient d'un arrêt à l'autre. À chaque arrêt, la tâche suivie est relue : devenue courante, elle a ses registres réels ; disparue, le suivi est levé et la console le dit. **Revenir au cœur** (clic droit) rend le contexte du cœur.

## Reprendre une tâche, pas à pas

**Go jusqu'à sa reprise** (clic droit dans la vue RTOS) lance la cible jusqu'à ce que la tâche reprenne, là où elle est suspendue. Un breakpoint masqué y est posé, avec pour condition « la tâche courante est elle », et retiré à la reprise suivante. Un script va aussi jusqu'à son retour dans une frame appelante : `go_task("worker", frame=k)`.

Un pas demandé sur la tâche suivie, suspendue, la fait d'abord reprendre. Pour l'extérieur, c'est une seule exécution, et la console dit jusqu'où :

| Pas | Effet sur une tâche suivie suspendue |
| --- | --- |
| Step, Step Over | Go jusqu'à sa reprise dans la frame choisie (ou la première hors du noyau), puis la ligne finie par gdb |
| Step Out (Go.Return) | jusqu'au retour dans l'appelante de la frame choisie |
| Step instruction | sa prochaine instruction, là où elle reprend |

Sur la tâche courante, les pas sont ceux de gdb. Un Step Over sur un appel bloquant (`vTaskDelay`, `xQueueReceive`, `ztimer_sleep`, `tx_thread_sleep`, `k_msleep`) reste dans la tâche, même si l'ordonnanceur passe par d'autres entre-temps : vérifié pour les quatre RTOS.

Une fonction développée en ligne dans son appelante partage son pc ; par exemple, `vPortSetBASEPRI` l'est dans `vPortExitCritical` (port ARM_CM3). Son retour n'a donc pas d'adresse fixe. `go_task(frame=k)` est refusé quand la frame k-1 est développée en ligne dans la frame k ; Step Out va au pc commun, puis gdb finit la fonction.

## Breakpoint limité à une tâche

Clic droit sur une tâche › **Breakpoint, cette tâche seulement…** : le breakpoint ne s'arrête que si cette tâche tourne. La condition porte sur le bloc de contrôle courant du RTOS ; elle s'ajoute à celle du breakpoint, s'il en a une. Dans une interruption, la tâche courante est celle qui a été interrompue. Script : `gdbtrace.break_("vTaskDelay", task="worker")` ; outil MCP `break`, paramètre `task`.

## OpenOCD et `--rtos`

`--openocd … --rtos` (clé `serveur.rtos: auto`) active le support RTOS d'OpenOCD : chaque tâche devient aussi un thread de gdb (vue Threads, outil MCP `threads`). Zephyr doit alors exporter `_kernel_thread_info` (`CONFIG_DEBUG_THREAD_INFO`).

GdbTrace garde pourtant sa propre lecture du contexte des tâches. OpenOCD 0.12 relit les registres d'une tâche suspendue d'après une disposition de pile figée, qui ne suit plus ces versions :

| RTOS | Ce qu'OpenOCD 0.12 lit faux pour une tâche suspendue |
| --- | --- |
| RIOT 2026.10 | r4-r11, décalés d'un mot (RIOT range r4-r11 puis EXC_RETURN) ; avec un contexte FPU, tous les registres |
| ThreadX v6 (port cortex_m) | tous les registres, pc compris : EXC_RETURN en bas de pile, absent de sa disposition |
| Zephyr | avec la FPU partagée, le sp d'un thread sans contexte FPU (72 octets trop haut : un cadre étendu compté pour chaque thread) |

Seul le thread de l'arrêt porte les registres du cœur sous OpenOCD `--rtos`. Le contexte d'une tâche suivie y est donc écrit, puis le thread choisi avant est remis, avec les registres réels. Le test sur carte (`tests/test_board_rtos.py`) compare les threads d'OpenOCD aux nôtres ; il passe sur la Nucleo-F446RE pour les trois RTOS.

## Démos

Chaque démo a les mêmes tâches (`producer`, `consumer`, `worker`, `sleeper`, `hog`), qui échangent des messages et se partagent un mutex. Elle a aussi une faute à la demande et écrit le journal des tâches en RAM. Une tâche `fpu` s'y ajoute sur un Cortex-M4F : elle charge s16-s31 autour d'un appel bloquant, pour vérifier le contexte FPU relu.

| Démo | Construire | Lancer (QEMU) |
| --- | --- | --- |
| FreeRTOS (M3 ; M4F) | `make -C examples/freertos` | `examples/freertos/freertos.elf` ; `freertos-m4f.elf --machine mps2-an386` |
| RIOT (M0, micro:bit) | `tools/fetch_riot.sh` (RIOT 2026.10 dans `.cache/riot`), puis `make -C examples/riot` | `examples/riot/riot.elf --machine microbit` |
| ThreadX (M3 ; M4F) | `make -C examples/threadx` (noyau v6.4.2 dans le dépôt) | `examples/threadx/threadx.elf` ; `threadx-m4f.elf --machine mps2-an386` |
| Zephyr (M3 ; M4F) | `tools/fetch_zephyr.sh` (Zephyr v4.5.0 dans `.cache/zephyr` ; il faut `dtc`, `cmake`, `ninja`), puis `make -C examples/zephyr` | `examples/zephyr/zephyr.elf` ; `zephyr-m4f.elf --machine mps2-an386` |

Sur carte, par OpenOCD avec `rtos: auto`, chaque démo a sa configuration, qui la programme :

| Carte | RIOT | ThreadX | Zephyr |
| --- | --- | --- | --- |
| Nucleo-F446RE (M4F) | `make -C examples/riot BOARD=nucleo-f446re`, `configs/nucleo-f446re-riot.yaml` | `make -C examples/threadx`, `configs/nucleo-f446re-threadx.yaml` | `tools/fetch_zephyr.sh --stm32`, `make -C examples/zephyr nucleo`, `configs/nucleo-f446re-zephyr.yaml` |
| Nucleo-F072RB (M0) | `make -C examples/riot BOARD=nucleo-f072rb`, `configs/nucleo-f072rb-riot.yaml` | — | — |

## Temps des tâches

La vue **Temps des tâches** mesure exactement le temps de chaque tâche, sans échantillonnage. Elle donne par tâche les activations, le temps brut, le temps net (sans les exceptions), la part du temps, la tranche maximale et la moyenne. Un chronogramme montre les dernières tranches, une rangée par tâche, avec la durée au survol. Avec une trace d'instructions, un double-clic sur une tranche (ou sur une tâche du tableau : sa dernière tranche) la montre dans la vue Trace ([Trace par tâche](Trace-ETM#trace-par-tâche)).

Côté firmware, trois lignes dans `FreeRTOSConfig.h` et la fonction `gdbtrace_task_switched_in` de `examples/freertos/main.c`, appelée à chaque changement de tâche avec le TCB entrant et le compte des ticks :

```c
#define GDBTRACE_TASK_PORT 31
void gdbtrace_task_switched_in(void *tcb, uint32_t ticks);
#define traceTASK_SWITCHED_IN() gdbtrace_task_switched_in((void *)pxCurrentTCB, \
                                    (uint32_t)(xTickCount + xPendedTicks))
```

La fonction donne chaque changement de deux façons. La mesure du temps vient de l'une ou de l'autre, jamais des deux ; le journal en RAM est lu dans tous les cas, pour la [trace par tâche](Trace-ETM#trace-par-tâche) :

| Chemin | Quand | Ce qu'il faut |
| --- | --- | --- |
| **ITM** : le TCB sur le port 31, horodaté par l'ITM | une capture SWO tourne | `--swo-config`, ou Trace › ETM par SWO… ; inerte tant que le débogueur n'a pas activé l'ITM |
| **Journal en RAM** : l'anneau `gdbtrace_task_log` (256 entrées, 2 Ko), écrit par `gdbtrace_task_log_write` (`examples/common/gdbtrace_task_log.c`), horodaté en cycles d'après SysTick et le compte des ticks | pas de capture SWO, et sur un Cortex-M0/M0+ (pas d'ITM) | un canal mémoire en marche (OpenOCD, QEMU) : la vue lit les nouvelles entrées pendant la marche, puis la fin à l'arrêt |

Par le journal en RAM, le temps net est le temps brut : pas de trace des exceptions. Si l'anneau se remplit entre deux lectures (sonde lente, changements très fréquents), les plus vieilles entrées sont perdues, et la vue le dit. La RAM survit au reset et à la programmation : après l'un ou l'autre, l'anneau encore en RAM est celui de l'exécution précédente, et ses blocs de contrôle n'en sont plus (une programmation peut passer l'image par un tampon en RAM) ; GdbTrace l'oublie et attend que le firmware le remette à zéro au démarrage. Les noms des tâches sont relus quand l'anneau repart.

Les démos des autres RTOS écrivent le même journal, par le même `gdbtrace_task_log_write`, depuis le crochet de leur noyau :

| RTOS | Crochet | Horodatage |
| --- | --- | --- |
| RIOT | `sched_register_cb` (module `sched_cb`) ; 0 quand plus aucun thread n'est prêt (`sched_arch_idle`) | µs (ztimer) |
| ThreadX | `_tx_execution_thread_enter` (`TX_ENABLE_EXECUTION_CHANGE_NOTIFY`) ; aussi le port ITM 31 ; 0 par `_tx_execution_thread_exit` quand l'ordonnanceur n'a plus de thread à lancer | cycles (SysTick et ticks) |
| Zephyr | `sys_trace_thread_switched_in_user` (`CONFIG_TRACING_USER`) | `k_cycle_get_32` |

Le bloc 0 est le temps où le cœur attend sans tâche : la vue le nomme « (inactif) ». Le firmware déclare la fréquence de ses horodatages par la constante `gdbtrace_task_log_hz` ; sans elle, ce sont des cycles du cœur. La vue et `gdbtrace.task_times()` disent l'horloge prise.

## Vue Threads (programme de l'hôte)

- Pour chaque thread : numéro gdb, nom (`pthread_setname_np`), LWP, état, cœur et position.
- Le thread courant est en gras ; celui qui a provoqué l'arrêt est rappelé en tête.
- **Double-clic** (programme arrêté) : le thread devient courant, et registres, pile, source et pas à pas portent sur lui.
- La liste suit la création et la fin des threads, même en marche. Tous les threads s'arrêtent ensemble (mode all-stop de gdb), sauf en mode non-stop.

**Mode non-stop** (`--non-stop`) : un thread s'arrête et repart seul, les autres continuent ; un breakpoint n'arrête que le thread qui l'atteint.

- Les vues suivent un thread, en gras : celui qui vient de s'arrêter, ou celui choisi (double-clic, ou clic droit › Suivre ce thread). Arrêté, il s'inspecte et avance en pas à pas pendant que les autres tournent.
- Clic droit › **Arrêter ce thread** / **Relancer ce thread** ; Go et Break valent pour tous les threads.
- Les breakpoints à action y sont des arrêts ordinaires.

Le programme a son propre terminal : sa sortie arrive dans la console. À la fin du programme, l'état passe à TERMINÉ avec son code de sortie ; **Go** le relance, **Reset** le relance arrêté au début de `main`. Un processus attaché (`--pid`) ne se relance pas : GdbTrace ne l'a pas lancé. Démo : `examples/native/pthreads.c` (producteur, consommateur et moniteur nommés).

## Pour aller plus loin

### Programmes natifs et pthreads (vue Threads)

Un ELF qui n'est pas ARM (ou `--native`) est un programme de l'hôte : gdb l'exécute lui-même,
sans serveur ni chargement, et il s'arrête au début de `main`. `--args '…'` lui passe ses
arguments (syntaxe shell), `--cwd` son répertoire de travail. Il a son propre terminal : sa
sortie arrive dans la console, et `gdbtrace.s.send_input("…")` écrit sur son entrée (elle ne
peut pas se mêler aux échanges avec gdb).

- **Vue Threads** : numéro gdb, nom (`pthread_setname_np`), LWP, état, cœur, et où en est
  chaque thread. Le thread courant est en gras, celui qui a provoqué l'arrêt est rappelé en
  tête. Double-clic (programme arrêté) : il devient le thread courant, et registres, pile,
  source et pas à pas portent sur lui. La liste suit la création et la fin des threads, même
  en marche (tous les threads s'arrêtent ensemble : mode all-stop de gdb).
- **En marche** : les vues Mémoire et Watch lisent `/proc/<pid>/mem`.
- **Fin du programme** : état TERMINÉ, avec son code de sortie ; Go le relance, Reset le
  relance arrêté au début de `main`.
- Console : `gdbtrace.threads()` (liste, « * » = courant), `gdbtrace.thread("producer")`
  (par nom ou numéro ; retourne sa pile).

Démo : `examples/native/pthreads.c` (producteur, consommateur et moniteur nommés, file
protégée par mutex et variables de condition ; `./pthreads N` s'arrête après N tours).

**Processus déjà lancé** (`--pid PID`, ELF par défaut `/proc/PID/exe`) : gdb s'y attache et
l'arrête là où il en est ; Reset et la relance sont refusés (GdbTrace ne l'a pas lancé) ; à la
déconnexion, il est détaché et continue. Il faut avoir le droit de le tracer (même
utilisateur, et `kernel.yama.ptrace_scope` à 0, sinon CAP_SYS_PTRACE) : GdbTrace le dit.

**Programme servi par gdbserver** (`--remote HOST:PORT` avec un ELF de l'hôte) : avec
`gdbserver --multi HOST:PORT`, GdbTrace lance le programme (`--remote-exec` : son chemin côté
serveur, l'ELF par défaut ; `--args`, `--cwd`) et le relance ; avec `gdbserver HOST:PORT prog
…`, il est déjà chargé, GdbTrace va jusqu'à `main` (pas de relance). Arrêt au début de `main`
dans les deux cas. GdbTrace ne sonde pas le port : gdbserver prendrait la sonde pour son
client. Mémoire en marche par `/proc/<pid>/mem` si le serveur est sur cette machine.

**Mode non-stop** (`--non-stop`) : un thread s'arrête et repart seul, les autres continuent
(un breakpoint n'arrête que le thread qui l'atteint). Les vues suivent un thread, en gras dans
la vue Threads : arrêté, il est inspecté et avance en pas à pas pendant que les autres
tournent. Go et Break valent pour tous les threads ; clic droit dans la vue Threads › Arrêter
ce thread / Relancer ce thread ; `gdbtrace.thread_stop("producer")`,
`gdbtrace.thread_resume(…)`. Les breakpoints à action y sont des arrêts ordinaires.

### Vue RTOS, RTOS par RTOS

La vue lit les structures du noyau directement en mémoire : rien à ajouter au firmware, et
elle fonctionne avec QEMU, OpenOCD ou J-Link. Leur disposition (offsets des blocs de contrôle,
des listes, des objets) est lue une fois dans le DWARF via gdb, ce qui respecte la
configuration réelle du noyau. En marche, une lecture faite pendant un changement de contexte
peut être incohérente ; elle est détectée (chaînage, compteurs, identifiants), relancée
jusqu'à 4 fois, sinon ignorée.

- **FreeRTOS** : listes des tâches prêtes, en attente, suspendues et supprimées ; état,
  priorité (et priorité de base en cas d'héritage par mutex), pile utilisée / taille, octets
  jamais utilisés (même calcul que `uxTaskGetStackHighWaterMark`, remplissage 0xA5), % CPU
  (`ulRunTimeCounter`), objet attendu (queue, sémaphore, mutex ou délai). Objets du noyau par
  le registre des queues (`configQUEUE_REGISTRY_SIZE` > 0). La tâche courante qu'un SysTick a
  interrompue entre deux listes reste montrée (`pxCurrentTCB`).
- **RIOT** : `sched_threads[pid]` (pid vérifié dans chaque bloc), `sched_active_thread` ; quand
  le cœur dort, aucun thread ne tourne (pas de thread idle sur Cortex-M). La pile va de
  `stack_start` au `thread_t`, placé en haut ; avec `DEVELHELP`, chaque mot de la pile contient
  d'abord sa propre adresse (le motif de `thread_measure_stack_free`). Objets : mutex globaux
  (détenteur, threads en attente), file de messages de chaque thread.
- **ThreadX** : listes circulaires des threads et des objets créés, identifiants contrôlés
  (« THRD »…) ; `_tx_thread_current_ptr` est nul quand l'ordonnanceur attend. Objet attendu
  par `tx_thread_suspend_control_block`. Objets : queues, sémaphores, mutex (détenteur),
  drapeaux d'événements, pools d'octets et de blocs. La marque de pile au motif 0xEF descend
  plus bas que `tx_thread_stack_highest_ptr`, qui n'est que le SP le plus bas vu avant un
  changement de contexte.
- **Zephyr** : `_kernel.threads` chaîné par `next_thread` (`CONFIG_THREAD_MONITOR`),
  `_kernel.cpus[0].current` (le thread idle quand le cœur dort) ; états par les bits de
  `base.thread_state`, objet attendu par `base.pended_on`. Objets définis statiquement
  (`K_SEM_DEFINE`, `K_MUTEX_DEFINE`, `K_MSGQ_DEFINE`), nommés d'après leur symbole.

Contexte d'une tâche suspendue, sous le SP sauvé :

| RTOS | Contenu, adresses croissantes |
| --- | --- |
| FreeRTOS | ARM_CM3 : r4-r11, puis le cadre matériel ; ARM_CM4F, ARM_CM7 : r4-r11, EXC_RETURN, s16-s31 avec la FPU, puis le cadre matériel ; ARM_CM0 depuis V11.3 : EXC_RETURN, r4-r11 |
| RIOT | r4-r11, EXC_RETURN, s16-s31 avec la FPU, puis le cadre matériel ; ARMv6-M : r8-r11, r4-r7, EXC_RETURN |
| ThreadX | EXC_RETURN, s16-s31 avec la FPU, r4-r11, puis le cadre matériel |
| Zephyr | r4-r11 et psp dans `callee_saved` du `k_thread`, s16-s31 dans `arch.preempt_float` (`CONFIG_FPU_SHARING`), le cadre matériel à psp |

La frame factice du bas de chaque pile (fonction de fin de tâche : `prvTaskExitError`,
`sched_task_exit`, `_tx_thread_shell_entry`) est retirée.

### Temps des tâches (vue Temps des tâches, TASK.STATistic)

Le temps de chaque tâche RTOS, mesuré exactement (pas d'échantillonnage). À chaque
changement de tâche, le firmware écrit l'adresse du TCB entrant sur le port ITM 31 ; avec
l'horodatage ITM, chaque tranche d'exécution est datée. GdbTrace relit le nom de la tâche
dans le TCB.

La vue donne, par tâche :
- le nombre d'activations ;
- le temps brut, et le temps net sans les exceptions (d'après la trace des exceptions du
  DWT) ;
- la part du temps, et les tranches maximale et moyenne.

Le chronogramme montre les dernières tranches, une rangée par tâche, avec la durée au survol.

Côté firmware FreeRTOS, trois lignes dans `FreeRTOSConfig.h` et la fonction
`gdbtrace_task_switched_in` de `examples/freertos/main.c` :

```c
#define GDBTRACE_TASK_PORT 31
void gdbtrace_task_switched_in(void *tcb, uint32_t ticks);
#define traceTASK_SWITCHED_IN() gdbtrace_task_switched_in((void *)pxCurrentTCB, \
                                    (uint32_t)(xTickCount + xPendedTicks))
```

Deux chemins ; la mesure vient de l'un ou de l'autre, jamais des deux (le journal est lu
dans tous les cas, pour la trace par tâche) :
- **ITM** : le TCB sur le port 31, avec l'horodatage ITM ; il faut une capture SWO ou de
  trace (`--swo-config`, Trace › ETM par SWO…) ; inerte tant que l'ITM n'est pas activé ;
- **journal en RAM**, sans capture SWO et sur un Cortex-M0/M0+ (pas d'ITM) : l'anneau
  `gdbtrace_task_log` (256 entrées, 2 Ko), horodaté en cycles d'après SysTick et le compte
  des ticks, lu en marche par le canal mémoire (OpenOCD, QEMU), puis à l'arrêt. Temps net =
  brut (pas de trace des exceptions) ; un anneau dépassé entre deux lectures est signalé. Script : `gdbtrace.task_times()`, `gdbtrace.task_timeline(30)`. Validé : le crochet de
la démo reçoit exactement `pxCurrentTCB` à chaque changement (vérifié sous QEMU), calculs
sur des flux ITM reconstitués, et capture réelle validée sur Nucleo-F746ZG (test sur carte).
