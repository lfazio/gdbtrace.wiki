Le développement avance par jalons ; ✅ : fait et validé, 🚧 : fait, à valider sur carte.

| Jalon | Contenu | État |
|---|---|---|
| 1. Run-control | Go/Break/Step/Over/Out/Asm/Reset, breakpoints (logiciels, matériels, watchpoints), vues Fichiers, Source, Désassemblage (source C mêlée), Registres, Mémoire, Watch, Pile, Breakpoints | ✅ |
| 2. Scripting | Console Python avec l'objet `gdbtrace`, scripts `--script`, mode `--batch` | ✅ |
| 3. Vues en direct | Mémoire, Watch et périphériques rafraîchis cible en marche (OpenOCD TCL / QEMU QMP), vue Périphériques CMSIS-SVD | ✅ |
| 4. RTOS | Vue FreeRTOS (tâches, piles, CPU, queues/mutex/sémaphores), contexte et pile d'appels de chaque tâche, en direct | ✅ |
| 5. Trace SWO/ITM | printf ITM, trace des exceptions, profilage statistique (fonctions, lignes, tâches) par SWO ou lecture du PC en marche | ✅ |
| 6. Trace ETM | Trace d'instructions ETMv3 (Cortex-M3/M4) : listing avant l'arrêt, flot d'appels, couverture ; ETM simulé sous QEMU ; décodage validé contre OpenCSD | ✅ |
| 7. Analyse temporelle | Durées par fonction et par exception (appels, brut, net, min/max/moy), chronogramme des appels ; ETM cycle-accurate (validé contre OpenCSD) ou modèle de cycles | ✅ |
| 8. Couverture de code | Couverture du code objet par la trace ETM, sans instrumentation : instructions, branches prises / non prises, lignes, fonctions ; cumul et fusion de campagnes ; rapports HTML et LCOV | ✅ |
| 9. MTB et ETM par SWO | Trace MTB des Cortex-M0+ (décodage validé sur chemins QEMU, démo M0+, MTB simulée) ; ETM d'un M3/M4 par la broche SWO, sans sonde de trace (validé sur Nucleo-F446RE) | ✅ (MTB à valider sur carte) |
| 10. ETMv4 (Cortex-M7) | Trace d'instructions de l'ETM-M7 (ETMv4.0) : décodage validé contre QEMU, OpenCSD et une vraie capture par SWO sur Nucleo-F746ZG ; version de l'ETM détectée ; ETM simulé v4 sous QEMU (`mps2-an500`) ; cycle-accurate (durées mesurées, validées contre DWT_CYCCNT sur F746 et N6) et horodatage | ✅ |
| 11. Trace ciblée et débogage avancé | Filtres de l'ETM (plages, start/stop) ; trace de données du DWT ; temps par tâche RTOS par ITM ; breakpoints à action et à compteur, Go.Till, Step.Change | ✅ |
| 12. Programmes natifs | Un ELF de l'hôte (x86-64, AArch64…) débogué sous gdb : arrêt au début de `main`, vue Threads (pthreads nommés, thread courant, changement de thread), mémoire lue en marche dans `/proc/<pid>/mem`, fin et relance du programme ; attachement à un processus lancé (`--pid`), programme servi par gdbserver, mode non-stop | ✅ |
| 13. ST-LINK_gdbserver et STM32N6 (Cortex-M55) | ST-LINK_gdbserver piloté derrière un relais RSP (mémoire en direct, reset système), image exécutée en RAM ; ITM par le SWO de la sonde ; ETMv4.5 écrit en RAM par l'ETR, lu en continu par le relais ; décodage ARMv8.1-M (boucles à faible coût, Helium) ; DWT de l'ARMv8-M ; validé sur Nucleo-N657X0-Q | ✅ |
| 14. Cortex-M0 et M0+ (STM32G0, STM32F0) | Nucleo-G070RB (M0+) et Nucleo-F072RB (M0) par OpenOCD : cœur ARMv6-M reconnu (CPUID), traces ITM, SWO et ETM refusées en le disant (console, vues de trace) ; profil par `DWT_PCSR` ; FreeRTOS port ARM_CM0 V11.3 (son cadre de pile), validé sous QEMU `microbit` ; test sur carte, passé sur la F072 (attachement sous reset, watchpoints qu'OpenOCD n'attribue pas, interruption doublée par un breakpoint, RTOS lu tâche par tâche en marche) | ✅ F072 ; 🚧 G070 (à valider sur carte) |
| 15. Configurations de session | Menu Configuration et `--config FICHIER.yaml` : cible (chemin de l'ELF, SVD), serveur (QEMU, OpenOCD, ST-LINK_gdbserver, gdb pour un programme de l'hôte, serveur déjà lancé), OS (vues RTOS, Temps des tâches ou Threads selon l'OS), script et couverture, trace ; une configuration = une ligne de commande ; exemples dans `configs/`, sessions des tests sur carte | ✅ |
| 16. Serveur MCP | Un agent (Claude Code…) pilote une session sans interface par le protocole MCP sur stdio : connexion avec les options de la ligne de commande, run-control, breakpoints, données (relues en marche), trace, couverture, timing, code Python avec l'objet `gdbtrace` | ✅ |
| 17. Nucleo-F446RE (Cortex-M4, ETMv3) | ETMv3 matériel par SWO validé : décodage identique à OpenCSD sur une vraie capture, tours de boucle exacts sur 440 appels ; stall effectif (ETMFFLR), options refusées par l'ETM signalées (pas de cycle-accurate sur un ETM-M4), filtre par le DWT avec ses trous de latence comblés ; alignement TPIU retrouvé sans synchro ; test sur carte | ✅ |
| 18. Mesure du temps sans trace | Chrono entre deux arrêts (SysTick et compte des ticks sur un Cortex-M0/M0+ et sous QEMU, `DWT_CYCCNT` au-delà) ; temps des tâches sans ITM par un journal en RAM (`gdbtrace_task_log`) lu en marche ; modèles de cycles Cortex-M0 et M0+ (manuels ARM) pour la MTB | ✅ (validé sur F072, F746, F446 et N6 ; cycles de la MTB à valider sur carte, comme la MTB) |
| 19. Débogage de tous les jours | Vue Faute (CFSR, HFSR, SFSR décodés, cadre empilé, ligne fautive ; cause déduite sur un Cortex-M0/M0+) et arrêt sur faute ; outils mémoire (enregistrer, charger, remplir, chercher, comparer) ; images HEX, S-record, binaire à programmer ; symboles d'autres ELF ; navigateur de symboles ; vue Terminal (semihosting, RTT) ; recherche et export CSV dans la trace | ✅ RTT en marche (F072, F746, F446, N6) ; 🚧 vector catch et semihosting d'OpenOCD (à valider sur carte) |
| 20. Analyse de trace avancée | Arbre d'appels (durées par chemin d'appel) ; statistiques d'exceptions (durée, période, gigue, préemptions, enchaînements) depuis la trace ou l'ITM ; variables échantillonnées sans trace par le canal mémoire (Cortex-M0, QEMU) ; compteurs de performance du DWT et de la PMU du Cortex-M55 | ✅ (compteurs du DWT sur F746 et F446, PMU sur N6) |
| 21. Serveur MCP clé en main | `.mcp.json` du dépôt : Claude Code trouve et lance le serveur seul, par `sh` (`CLAUDE_PROJECT_DIR`, `GDBTRACE_PYTHON`, `--root`) ; bilan de l'environnement (`--check`, outil `check`) ; 55 outils titrés et annotés (lecture seule, destructif), dont Go.Till, Step.Till / Step.Change, désassemblage, types, écriture, remplissage, recherche et fichiers mémoire, symboles ajoutés, périphériques SVD, valeurs des variables tracées, contexte des tâches et objets FreeRTOS, temps par tâche, filtre ETM, export de la trace et de la couverture ; guide pas à pas dans la notice | ✅ |
| 22. Toutes les puces Cortex-M | Tables ROM CoreSight parcourues (SCS, DWT, FPB, ITM, TPIU, ETM et sa version, CTI, MTB, PMU, ETF/ETR ; une puce sans ETM le dit) ; MPU décodée (ARMv7-M, ARMv8-M ; région citée par une MemManage) ; chargeur de flash générique exécuté sur la cible par gdb (FLM des CMSIS-Packs, chargeurs externes .stldr de STM32CubeProgrammer) ; puce décrite par son CMSIS-Pack (`--device` : SVD, mémoires, algorithmes, cœur vérifié) ; vue Système | ✅ (tables ROM : F746, F446, N6, F072 ; MPU : F746, F446, N6 ; FLM du pack Keil sur la F446 ; chargeur externe `.stldr` sur la N6) |
| 23. TrustZone et plusieurs cœurs | Monde du cœur arrêté (barre d'état, vue Registres : registres bancaires groupés Sécurisé / Non sécurisé) ; pile déroulée à travers les deux mondes (appels SG et BLXNS, FNC_RETURN) ; SAU décodé, MPU non sécurisée, SecureFault et CFSR non sécurisé ; démo `mps2-an505` à deux images (`--qemu-load`) ; plusieurs cœurs (`--core`) : processus du même serveur (QEMU `mps2-an521`) ou autre serveur gdb, sélecteur Cœur, Go / Break de tous, arrêt synchrone par CTI | ✅ état sécurisé et registres bancaires sur la N6 ; 🚧 pile des deux mondes, SAU, plusieurs cœurs et CTI (à valider sur carte) |
| 24. Distribution des durées | Histogramme des durées de chaque fonction et exception (trace d'instructions), des tranches de chaque tâche, des valeurs d'une variable tracée ; centiles p50/p90/p99, appels les plus longs avec leur position (vue Trace à cette position) ; onglet Distribution de la vue Timing, `gdbtrace.distribution()`, outil MCP | ✅ |
| 25. Retour arrière | Instantané (registres, `.data`, `.bss`, pile) à chaque reprise (`--replay`), registres et mémoire rejoués par Unicorn à toute position de la trace d'instructions ; valeurs inconnues propagées (périphériques, hors instantané), désynchronisation détectée ; exceptions et blocs IT ; pas par instruction et par ligne (gestionnaires enjambés), retour à l'appelant, breakpoint précédent ; vue Retour arrière, « Retour ici » de la vue Trace, `gdbtrace.replay`, outils MCP `replay_*`, Step.Back et Continuer en arrière dans VS Code ([Retour arrière](Retour-arrière)) | ✅ |
| 26. Intégration : DAP et VS Code, JUnit, trace sur disque | Adaptateur DAP (`python -m gdbtrace.dap`, sur BatchSession) : breakpoints de ligne (condition, passages, message), de fonction, d'instruction, fautes ; threads (pthreads, cœurs, tâches FreeRTOS), pile, locales, registres, périphériques du SVD, console (C, Python, gdb), pas, pause, mémoire, désassemblage ; pas en arrière annoncé avec le retour arrière ; extension VS Code (`vscode/gdbtrace`), nvim-dap, Emacs ; rapport JUnit des `test_*` d'un script et de `gdbtrace.check` (`--junit`, `script.junit`) ; trace sur disque (`--trace-record` : flux brut et index horodaté ; relecture `--trace-file` : couverture et timing au fil du décodage, Trace.List paginée par points de reprise) | ✅ (sous QEMU et sur l'hôte ; enregistrement sur carte : SWO de la F746 et de la F446, ETR de la N6) |
| 27. RISC-V | Cœur RV32 sous QEMU `virt` : architecture lue dans l'ELF, registres de l'ABI et CSR du mode machine décodés, fautes d'après `mcause` / `mepc` / `mtval` et arrêt sur faute, trace simulée (Trace.List, couverture, timing), chrono par `mtime`, FreeRTOS (port RISC-V, temps des tâches) ; options du Cortex-M refusées en le disant ([RISC-V](RISC-V)) | ✅ (QEMU) |
| 28. Caches, option bytes, trace de plusieurs cœurs | Caches L1 des M7 et M55 : géométrie, maintenance, lignes du M55, cohérence de la sonde ([Caches](Caches)) ; option bytes des STM32 F0, G0, F446, F74x : lecture décodée, écriture des seuls champs sûrs ([Option bytes](Option-bytes)) ; trace d'instructions de chaque cœur par le même funnel, un ID par cœur ([TrustZone et multi-cœur](TrustZone-et-multi-cœur)) | 🚧 |
| 29. RTOS RIOT, ThreadX et Zephyr | Interface RTOS commune (vues RTOS, Profil et Temps des tâches, API, MCP, DAP, `--os`) ; RIOT (micro:bit), ThreadX et Zephyr (`mps2-an385`) : tâches, états, piles et marques de pile, objets du noyau, contexte des tâches suspendues, temps des tâches par le journal en RAM ; breakpoint limité à une tâche ; débordement de pile signalé ([RTOS et threads](RTOS-et-threads)) | ✅ (QEMU) |
| 30. Débogage dans une tâche suspendue | Tâche suivie : registres (FPU comprise), pile, locales, Watch et source d'une tâche suspendue, d'un arrêt à l'autre, registres réels remis avant toute reprise ; reprise d'une tâche (`go_task`) ; pas depuis une tâche suivie ; démos Cortex-M4F sous QEMU `mps2-an386` ; démos RIOT, ThreadX et Zephyr sur Nucleo-F446RE et F072RB, par OpenOCD `--rtos` (ses threads comparés aux nôtres) ; MCP (`task` de `backtrace`, `registers`, `evaluate`, `go`), DAP (locales et registres des frames de tâche, pas sur le fil d'une tâche) ([RTOS et threads](RTOS-et-threads)) | ✅ QEMU, F446RE ; 🚧 F072RB |
| 31. Trace par tâche | Chaque instruction tracée rattachée à sa tâche, par alignement des appels de l'écrivain du journal sur ses entrées : colonne et filtre Tâche (vues Trace, Timing, Couverture), saut d'une tranche du chronogramme à la trace, `trace_tasks` et paramètre `task` (API, MCP), `--task-hook` ; ETM, MTB et trace RISC-V ([Trace par tâche](Trace-ETM#trace-par-tâche)) | ✅ |
| 32. Thème | Interface habillée par ttkbootstrap : 15 familles de thèmes, claires et sombres, menu Affichage, barre d'outils et pastilles d'état, boîtes de dialogue au thème ; repli sans ttkbootstrap ([Thème](Interface#thème)) | ✅ |
| 33. Accueil et commandes | Page d'accueil, palette de commandes (`Ctrl+Maj+P`), raccourcis configurables, sélecteur de fichiers au thème ; lancement sans ELF ([Interface](Interface)) | ✅ |
| 34. Vue Source | Coloration, recherche, aller à la ligne, historique de navigation, définition (`F12`), valeur au survol, menu contextuel (Go jusqu'ici, Placer le PC), marge couverture / exécutions / profil ; `gdbtrace.definition`, recherche `ligne main.c:42` dans la trace ([Vue Source](Interface#vue-source)) | ✅ |

## Validation sur carte

Chaque jalon est d'abord validé sous QEMU. Il est ensuite passé sur chaque carte de test qui a la fonction : un test par carte, lancé à chaque release ([Tests](Tests)).

✅ : passé sur la carte ; 🚧 : test prêt, pas encore passé ; — : la carte n'a pas la fonction.

| Jalon | F746ZG (M7) | N657X0-Q (M55) | F446RE (M4) | F072RB (M0) | G070RB (M0+) |
|---|---|---|---|---|---|
| 1. Run-control | ✅ | ✅ | ✅ | ✅ | 🚧 |
| 2. Scripting | ✅ | ✅ | ✅ (et `--batch`) | ✅ | 🚧 |
| 3. Vues en direct | ✅ OpenOCD TCL | ✅ relais ST-LINK | ✅ OpenOCD TCL | ✅ OpenOCD TCL | 🚧 |
| 4. RTOS | ✅ | ✅ | ✅ | ✅ | 🚧 |
| 5. Trace SWO/ITM | ✅ | ✅ SWO de la sonde | ✅ | ✅ profil par `DWT_PCSR` (pas d'ITM) | 🚧 profil par `DWT_PCSR` |
| 6. Trace ETM (ETMv3) | — | — | ✅ = OpenCSD | — | — |
| 7. Analyse temporelle | ✅ | ✅ cycle-accurate, horodatage | ✅ | — | — |
| 8. Couverture de code | ✅ | ✅ | ✅ | — | — |
| 9. ETM par SWO | ✅ ETMv4 | — | ✅ ETMv3 | — | — |
| 10. ETMv4 (Cortex-M7) | ✅ | — | — | — | — |
| 11. Trace ciblée | ✅ trace de données, temps par tâche (ITM) | ✅ filtre par le DWT, trace de données (ARMv8-M) | ✅ filtres plage et start/stop | ✅ breakpoints à compteur et à message, Go.Till | 🚧 |
| 13. ST-LINK_gdbserver, STM32N6 | — | ✅ ETMv4.5 par l'ETR, boucles LE | — | — | — |
| 14. Cortex-M0 et M0+ | — | — | — | ✅ | 🚧 |
| 15. Configurations | ✅ | ✅ | ✅ | ✅ | 🚧 |
| 17. Nucleo-F446RE | — | — | ✅ | — | — |
| 18. Mesure du temps | ✅ `DWT_CYCCNT` | ✅ `DWT_CYCCNT` | ✅ `DWT_CYCCNT` | ✅ SysTick ; journal des tâches en RAM | 🚧 |
| 19. Débogage de tous les jours | ✅ RTT | ✅ RTT par le relais | ✅ RTT | ✅ RTT | 🚧 |
| 20. Analyse de trace avancée | ✅ compteurs du DWT | ✅ PMU | ✅ compteurs du DWT | — | — |
| 22. Toutes les puces Cortex-M | ✅ tables ROM (sans CTI), MPU | ✅ tables ROM, MPU, flash XSPI par un `.stldr` | ✅ tables ROM, MPU, flash par le FLM du pack Keil | ✅ tables ROM (pas d'ETM, dit), pas de MPU | 🚧 |
| 23. TrustZone | — | ✅ monde sécurisé, registres bancaires (vue Registres) | — | — | — |
| 26. Trace sur disque | ✅ ETMv4 et ITM en trames TPIU (SWO) | ✅ ETM de l'ETR, ITM du SWO dans `FICHIER.itm` | ✅ ETMv3 (start/stop) et ITM par SWO | — | — |
| 28. Caches | ✅ 4 Ko + 4 Ko ; la sonde voit le D-cache | ✅ 32 Ko + 32 Ko, lignes lues (sale, propre) ; la sonde voit le D-cache | — | — | — |
| 28. Option bytes | ✅ lecture, écriture | — (OTP du BSEC) | ✅ lecture, écriture | 🚧 | 🚧 |
| 29. RIOT, ThreadX, Zephyr | — | — | ✅ RIOT, ThreadX, Zephyr | 🚧 RIOT | — |
| 30. Tâche suivie, `--rtos` | — | — | ✅ contexte FPU, `go_task`, breakpoint par tâche, threads d'OpenOCD comparés | 🚧 `go_task`, breakpoint par tâche, threads d'OpenOCD comparés | — |
| 31. Trace par tâche | ✅ ETMv4 par SWO, cœur à 4 MHz (à 16 MHz, la trace déborde aux changements de tâche) | ✅ ETMv4 par l'ETR | — | — | — |

Les démos RTOS sur carte (29, 30) ne visent que la F446 (M4F, FPU) et la F072 (M0) ; les autres cartes gardent leur démo FreeRTOS. Les autres jalons ne dépendent pas d'une carte. Ils sont validés sous QEMU et sur l'hôte : programmes natifs (12), serveur MCP (16, 21), distribution des durées (24), retour arrière (25 ; comparé à QEMU pas à pas), DAP et JUnit (26), RISC-V (27 ; aucune carte RISC-V de test), interface (32 à 34 ; les tests sur carte la font tourner en entier).

Ce qu'aucune carte de test n'a encore passé :
- la MTB (9, 18) : le M0+ de la STM32G070 n'en a pas ;
- la vue Faute sur une vraie faute, le vector catch et le semihosting par OpenOCD (19) ;
- la démo RIOT et la tâche suivie sur un Cortex-M0 (29, 30) : test prêt pour la Nucleo-F072RB, `tests/test_board_rtos.py -k riot-f072` ;
- le port de trace parallèle ;
- plusieurs cœurs et l'arrêt synchrone par CTI (23), la trace de deux cœurs par le funnel (28) : aucune carte de test n'a deux cœurs (STM32H7 à faire) ;
