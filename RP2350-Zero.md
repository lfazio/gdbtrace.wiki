La RP2350-Zero porte une RP2350 de Raspberry Pi : deux Cortex-M33 (ARMv8-M Mainline), chacun avec son ETMv4.2, son ITM et son CTI. Elle n'a pas de sonde : une seconde RP2350-Zero en fait une, avec le firmware debugprobe de Raspberry Pi (CMSIS-DAP). GdbTrace y passe par l'OpenOCD de Raspberry Pi. C'est la carte de test des sessions à deux cœurs.

| | RP2350-Zero |
| --- | --- |
| Puce | RP2350 (SYSINFO.CHIP_ID 0x0004927) |
| Cœurs | deux Cortex-M33, 150 MHz ; ETMv4.2, ITM, CTI chacun |
| Flash, RAM | 4 Mo (QSPI, exécutée en place), 520 Ko |
| Sonde | debugprobe (CMSIS-DAP, USB 2e8a:000c) sur une autre RP2350-Zero |
| Configuration OpenOCD | `configs/rp2350-zero.cfg` (OpenOCD de Raspberry Pi) |
| SVD | `RP2350.svd` du Pico SDK |
| Firmware d'exemple | `examples/rp2350` |
| Configuration de session | `configs/rp2350-zero.yaml` ; port de trace par la sonde : `configs/rp2350-zero-probe.yaml` |

## La sonde

Le firmware debugprobe se construit pour la RP2350-Zero avec la configuration `board_rp2350_zero_config.h` (un fork de debugprobe, branche `feature/rp2350-zero`) : SWCLK sur GP2, SWDIO sur GP3, UART sur GP4/GP5. La branche `feature/tpiu-capture` y ajoute la capture du port de trace parallèle sur GP7 à GP11 ([plus bas](#trace--le-port-parallèle-capturé-par-la-sonde)) ; sans elle, ces broches restent libres. La RP2350-Zero ne sort pas la broche RUN : le reset passe par le SWD.

Câblage, de la sonde vers la cible :

| Sonde | Cible |
| --- | --- |
| GP2 | SWCLK |
| GP3 | SWDIO |
| GND | GND |
| 5V | 5V (la cible est alimentée par la sonde) |
| GP7 à GP11 | GP1 à GP5 : TRACECLK, TRACEDATA0-3 (port de trace, branche `feature/tpiu-capture`) |

Cible alimentée par la sonde : ne pas brancher en plus son USB.

## OpenOCD de Raspberry Pi

OpenOCD 0.12.0 ne connaît pas la RP2350 (port de débogage ADIv6, flash par les fonctions de sa ROM). Il faut celui de Raspberry Pi (github.com/raspberrypi/openocd, branche `sdk-2.2.0`), installé à part : `--openocd-bin` (clé `serveur.openocd-bin`) le désigne, la configuration fournie l'attend dans `.cache/openocd-rp`.

`configs/rp2350-zero.cfg` sert les deux cœurs chacun sur son port gdb (`USE_SMP 0`) : le cœur 0 sur 3333, le cœur 1 sur 3334. En SMP (défaut de `target/rp2350.cfg`), OpenOCD les montrerait comme deux threads d'un seul port, arrêtés ensemble par lui ; ici chaque cœur a sa session gdb, et l'arrêt croisé passe par les CTI. Plusieurs sondes CMSIS-DAP branchées : `CMSIS_DAP_SERIAL=<numéro de série USB>` choisit la bonne.

Reset : « reset halt » puis une reprise, ce que fait GdbTrace. « reset run » relâche les cœurs l'un après l'autre : le cœur 0 lance le cœur 1, puis le relâchement du cœur 1 le renvoie dans la ROM de démarrage, où il attend pour toujours.

## Firmware d'exemple

`examples/rp2350` construit avec le Pico SDK la démo FreeRTOS de `examples/freertos` sur le cœur 0 (port ARM_CM33_NTZ) et une boucle nue sur le cœur 1 (`core1_step`, qui lit une donnée écrite par le cœur 0), plus un tampon de trace de 32 Ko aligné (`__trace_buffer__`). Image en flash, programmée par OpenOCD ; `rp2350.uf2` pour le mode BOOTSEL.

```bash
tools/fetch_pico_sdk.sh          # Pico SDK et picotool dans .cache (chaîne Debian : picolibc, libstdc++-arm-none-eabi)
make -C examples/rp2350          # CLK_KHZ=… pour une autre horloge système
make -C examples/rp2350 probe    # rp2350-30mhz.elf : à 30 MHz, pour le port de trace capturé par la sonde
```

`make probe` construit dans son propre répertoire (`build-30mhz`) : `rp2350.elf`, à 150 MHz, reste celui des autres sessions.

`make -C examples/rp2350` construit aussi, par le Pico SDK, les démos des fautes et du terminal des cartes Nucleo : `faults-rp2350.elf` (`examples/faults`, adresse sans mémoire 0x30000000, un gestionnaire par faute aux noms de la table du SDK, `isr_hardfault`…) et `terminal-rp2350.elf` (`examples/terminal`, semihosting et RTT).

## Lancer GdbTrace sur la carte

```bash
.venv/bin/python -m gdbtrace --config configs/rp2350-zero.yaml
```

Elle équivaut à :

```bash
.venv/bin/python -m gdbtrace examples/rp2350/rp2350.elf --program \
    --openocd configs/rp2350-zero.cfg --openocd-bin .cache/openocd-rp/bin/openocd \
    --core cpu1=127.0.0.1:3334 --cpu-hz 150000000 --os freertos \
    --svd .cache/pico-sdk/src/rp2350/hardware_regs/RP2350.svd \
    --etm-config --etm-port etr
```

Le sélecteur **Cœur** de la barre d'état choisit le cœur que montrent les vues ; **Go (tous les cœurs)** et **Break (tous les cœurs)** les visent tous ([TrustZone et multi-cœur](TrustZone-et-multi-cœur#plusieurs-cœurs)). Pour que l'arrêt d'un cœur arrête l'autre en quelques cycles, dans la console, cœurs arrêtés :

```python
gdbtrace.cti_sync()       # « arrêt synchrone par CTI (un canal par cœur) — cœur 0 : 0xe0042000 ; cpu1 : 0xe0042000 »
```

### Le Cortex-M33 dans les vues

Éprouvé sur la carte, par la session de `configs/rp2350-zero.yaml` (vues du GUI relevées) et les démos :

- **RTOS** : FreeRTOS du cœur 0 par son port ARMv8-M (ARM_CM33_NTZ) : contexte d'une tâche suspendue lu dans son cadre (PSPLIM, EXC_RETURN, r4-r11, puis s16-s31 si elle a un contexte FPU), pile déroulée, tâche suivie ; temps des tâches par le journal en RAM, lu en marche.
- **Registres et sécurité** : le Pico SDK tourne en **sécurisé** : barre d'état « S », registres bancaires Sécurisé / Non sécurisé, pile en PSP_S ; SAU lu (8 régions, la ROM de démarrage en garde une non sécurisée) ([TrustZone et multi-cœur](TrustZone-et-multi-cœur)).
- **Système** : tables ROM du M33 (SCS, DWT, FPB, ITM, ETMv4, CTI ; le TPIU est celui de la puce, hors de la table du cœur), MPU ARMv8-M Mainline (8 régions).
- **Mesures** : chrono par `DWT_CYCCNT`, compteurs du DWT, profil en marche par `DWT_PCSR`, RTT lu et acquitté en marche par OpenOCD, trace de données du DWT (Var.TRACE) par l'ITM de la FIFO de capture (session d'un cœur).
- **Fautes** (`faults-rp2350.elf`) : vue Faute et arrêt sur faute par le vector catch (OpenOCD et CMSIS-DAP : DEMCR tenu), mêmes causes que sur un Cortex-M7, sauf l'écriture à une adresse sans mémoire : BusFault **précise** sur le M33 (PRECISERR, BFAR), imprécise sur le M7 et le M4. Semihosting servi par OpenOCD (`terminal-rp2350.elf`).

### Go du cœur affiché seul

Go et Break visent le cœur affiché. Sans `cti_sync()`, l'autre cœur ne s'arrête pas avec lui, et deux choses sont dites :

- Le firmware du cœur 0 lance le cœur 1 par `multicore_launch_core1`, qui le **remet à zéro** (PSM) : la demande d'arrêt du débogueur part avec, et OpenOCD ne le dit pas au gdb du cœur 1, qui le montre arrêté alors qu'il tourne. GdbTrace le voit (DHCSR lu par la sonde : débogage actif, cœur en marche), relance sa session pour qu'elle le montre en marche, et le dit : « cœur cpu1 relancé hors de sa session (remis à zéro par le firmware) ».
- Trace par la FIFO de capture : un cœur qui tourne sans arrêt croisé est laissé hors du funnel pendant l'exécution ; sa boucle (12,5 Mo/s) remplirait l'anneau de 32 Ko, qui ne garderait rien du cœur arrêté. C'est dit (« cpu1 en marche sans arrêt croisé : hors du funnel pendant cette exécution ») ; Go et Break de tous les cœurs, ou `cti_sync()`, tracent les deux.

## Trace : la FIFO de capture

La RP2350 n'a pas de broche SWO ni d'ETR. Son TPIU sort sur un port parallèle de 4 bits (GP1 à GP5) et alimente aussi une **FIFO de capture** interne, qu'un canal DMA vide en mémoire. `--etm-port etr` prend ce chemin sur la RP2350 :

- TPIU en port de 32 bits vers la FIFO, formateur actif ; canal DMA 15 en anneau sur le tampon du firmware (`__trace_buffer__`, 1 à 32 Ko, aligné sur sa taille), relancé à chaque reprise ;
- à l'arrêt : ETM coupés, TPIU vidé, anneau lu ; les trames sont séparées par ID : 2 pour le cœur 0, 3 pour le cœur 1 ;
- l'anneau garde la fin de l'exécution : à 150 MHz, l'ETM du cœur 0 sous FreeRTOS produit environ 1,3 Mo/s, la boucle du cœur 1 environ 12,5 Mo/s ; 32 Ko couvrent quelques millisecondes. Un anneau qui a tourné est un début perdu, dit (« tampons pleins »).

Deux entrées du funnel au plus : avec trois (ITM et ETM des deux cœurs), la FIFO déborde à toute exécution de plus de quelques dizaines de millisecondes, quel que soit le temps de maintien du funnel ; avec deux, jamais (mesuré jusqu'à 14,5 Mo/s). Avec la trace des deux cœurs, l'ITM est donc laissé de côté, et c'est dit.

**ITM** : `--swo-config` sans broche SWO passe par la même FIFO (ID 1), lue à chaque arrêt. Les paquets de synchronisation de l'ITM (TCR.SYNCENA) y sont coupés : ils font déborder la FIFO ; horodatage, exceptions et échantillons de PC restent. Sans paquets de synchronisation, un anneau qui a tourné commence au milieu d'un paquet : quelques erreurs ITM au début de cette exécution-là.

Le temps des tâches passe par le journal en RAM `gdbtrace_task_log` (lu en marche par OpenOCD), comme sans SWO.

Une exécution qui suit un reset (ou une programmation) n'a pas de trace : le runtime du Pico SDK remet le DMA à zéro au démarrage. GdbTrace le voit (canal effacé) et le dit (« exécution sans trace ») ; la programmation de la capture est refaite à la reprise suivante.

## Trace : le port parallèle capturé par la sonde

Le TPIU sort aussi la trace sur le port parallèle de la puce : TRACECLK sur GP1 (horloge système / 2, données sur les deux fronts), TRACEDATA0-3 sur GP2 à GP5, sans broche TRACECTL. Le firmware de la sonde de la branche `feature/tpiu-capture` le capture (un automate PIO échantillonne les deux fronts, le DMA range les mots dans un anneau de 256 Ko) et le sert sur une interface USB à part, à côté de CMSIS-DAP. `--etm-port probe` prend ce chemin :

```bash
.venv/bin/python -m gdbtrace --config configs/rp2350-zero-probe.yaml
```

Elle équivaut à :

```bash
.venv/bin/python -m gdbtrace examples/rp2350/rp2350-30mhz.elf --program \
    --openocd configs/rp2350-zero.cfg --openocd-bin .cache/openocd-rp/bin/openocd \
    --cpu-hz 30000000 --os freertos --svd .cache/pico-sdk/src/rp2350/hardware_regs/RP2350.svd \
    --etm-config --etm-port probe --etm-width 4
```

- `--etm-width 1|2|4` : la largeur du port câblé (TRACEDATA0 seul, 0-1, ou 0-3) ; `--trace-probe SÉRIE` : la sonde qui capture, si plusieurs sont branchées (par défaut, la seule qui a l'interface de capture). pyusb est nécessaire (`pip install -e '.[probe]'`).
- Le formateur du TPIU passe en mode continu : sans TRACECTL, le repos du port n'est reconnaissable qu'à ses synchros. La sonde s'aligne sur elles et jette les mots de repos ; les demi-synchros que le TPIU glisse aussi au milieu des trames sont retirées par GdbTrace.
- Calibrage : à la connexion, GdbTrace fait émettre au port un motif connu et choisit le délai d'échantillonnage de la sonde. Cible dans la ROM de démarrage (après une programmation) : le firmware n'a pas encore réglé son horloge ni ses broches, le calibrage attend la première reprise après son démarrage. Cette exécution-là n'a pas de trace, et c'est dit. Un reset qui remet les broches (le Pico SDK le fait au démarrage) est vu à la reprise : calibrage refait.
- ETM du cœur 0 seul, lu à chaque arrêt : funnel limité à lui, l'anneau de 256 Ko de la sonde garde la fin de l'exécution.
- Les broches du port ne sont menées que pendant une capture : rendues à l'arrêt et à la déconnexion, à 2 mA et en front lent. Avec des fils volants, le port qui bat perturbe le SWD voisin (lectures fausses, connexions refusées).

Limites mesurées sur deux RP2350-Zero câblées par fils :

| Horloge de la cible | TRACECLK | Résultat |
| --- | --- | --- |
| 24 MHz | 12 MHz | 1 et 2 bits : chaque exécution décodée sans erreur, identique à OpenCSD |
| 30 MHz | 15 MHz | 2 bits : idem ; sessions fiables |
| 30 MHz | 15 MHz | 4 bits : décodé sans erreur, identique à OpenCSD ; mais environ une session sur deux perd des exécutions ou ne se connecte plus (écritures SWD en échec quand TRACEDATA2-3 battent) |
| 24 MHz | 12 MHz | 4 bits : pas mieux (trois sessions sur trois touchées) |
| 36 MHz | 18 MHz | calibrage réussi, mais le SWD perturbé par le port : arrêts et écritures de l'ETM en échec |
| 30 MHz | 15 MHz | mesuré de nouveau plus tard, mêmes fils : 1 bit aussi, environ une session sur deux en échec (écriture SWD refusée, Go qui ne revient pas) ; même taux avec la version précédente de GdbTrace |

Le programme PIO de la sonde (150 MHz) borne l'alignement sur les synchros à un TRACECLK d'environ 21 MHz (calcul : le SWD lâche avant, avec ces fils) ; au-delà, il faudrait une logique câblée (FPGA). Un anneau qui a tourné garde la fin de l'exécution, début perdu et dit.

En 4 bits, c'est le câblage qui limite, pas le débit : ni un SWD ralenti (2 MHz au lieu de 5) ni une cible plus lente n'y changent rien, alors qu'en 2 bits, sur les mêmes fils, chaque session est propre. Les deux fils de données de plus couplent dans ceux du SWD ; les pads sont déjà au plus faible (2 mA, front lent). Avec des fils volants : `--etm-width 2`. Pour 4 bits, soigner le câblage : un fil de masse entre le faisceau de trace et le SWD (ou SWCLK et SWDIO chacun avec une masse), fils SWD courts et loin de TRACEDATA2-3, au besoin des résistances série de 33 à 47 Ω côté cible. Avec ces fils, le SWD à 5 MHz rate aussi environ une lecture sur cent port au repos (aucune à 2 MHz).

## Test sur carte

`tests/test_board_rp2350.py`, en `--batch`, par la session de `configs/rp2350-zero.yaml` (firmware construit par le test et programmé à la connexion) :

1. deux sessions, une par cœur, et les deux CTI programmés (un canal par cœur) ;
2. quatre Go de tous les cœurs jusqu'à un breakpoint du cœur 0, le premier depuis un breakpoint : chaque fois, le cœur 1 est arrêté avec lui par le CTI ;
3. la trace des deux cœurs par la FIFO : chaque flux décodé sans erreur, celui du cœur 0 finit juste avant le breakpoint, celui du cœur 1 dans sa boucle ; la première exécution, qui suit la programmation, sans trace et dite ; aucun débordement de la FIFO ;
4. le flux du cœur 0 décodé aussi par OpenCSD (si `.cache/opencsd`) : même chemin, instruction par instruction ;
5. reset, puis Go de tous les cœurs : les deux cœurs repartent (cœur 1 lancé, compteur qui avance, ticks de FreeRTOS) ;
6. un cœur seul : ITM et ETM du cœur 0 par la FIFO (deux entrées du funnel), sans débordement, port 31 de l'ITM décodé, temps des tâches par le journal en RAM ; trace de données de `produced` (Var.TRACE, comparateur du DWT ARMv8-M) : chaque écriture du producteur, la dernière égale à la RAM ;
7. (`-k probe`) le port de trace capturé par la sonde, par la session de `configs/rp2350-zero-probe.yaml` (démo à 30 MHz construite par le test) : la première exécution part de la ROM de démarrage (sans trace, dite) ; les suivantes décodées sans erreur jusqu'au breakpoint, sonde jamais débordée, broches rendues cible arrêtée ; le flux du cœur 0 décodé aussi par OpenCSD : même chemin ; le firmware habituel (150 MHz) remis ensuite. Ignoré sans pyusb ou sans l'interface de capture sur la sonde ; `GDBTRACE_PROBE_WIDTH` : largeur câblée (4 par défaut).

Puis (`-k gui`, sous `xvfb-run`) la session GUI de `configs/rp2350-zero.yaml`, par le vrai point d'entrée, toutes les vues relevées (`tests/artifacts/board-rp2350-gui.json`) : console, réactivité, source, registres du M33 (FPU, bancs sécurisé et non sécurisé), pile (monde « S »), Watch à l'arrêt et en marche, tâches et piles FreeRTOS, périphériques du SVD, vue Faute, profil par `DWT_PCSR`, temps des tâches (noms des tâches à chaque phase), trace du cœur 0 par la FIFO (cœur 1 relancé hors de sa session et hors du funnel, dit), timing, couverture, chrono, compteurs, RTT, tables ROM et MPU, état de sécurité et SAU, suivi d'une tâche.

Les démos des fautes et du terminal passent par `tests/test_board_faults.py -k rp2350` (vraies fautes, vue Faute, vector catch, semihosting d'OpenOCD ; firmware habituel remis ensuite).

La carte est trouvée seule : sonde debugprobe dans `/sys` (2e8a:000c), puis SYSINFO.CHIP_ID lu par OpenOCD. `GDBTRACE_RP2350_SERIAL` impose la sonde. Relevé : `tests/artifacts/board-rp2350.json`. Rien n'est écrit dans l'OTP.

```bash
.venv/bin/python -m pytest tests/test_board_rp2350.py --boards=require
GDBTRACE_PROBE_WIDTH=2 .venv/bin/python -m pytest tests/test_board_rp2350.py -k probe --boards=require
```
