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
| Configuration de session | `configs/rp2350-zero.yaml` |

## La sonde

Le firmware debugprobe se construit pour la RP2350-Zero avec la configuration `board_rp2350_zero_config.h` (un fork de debugprobe, branche `feature/rp2350-zero`) : SWCLK sur GP2, SWDIO sur GP3, UART sur GP4/GP5, GP7 à GP11 laissés à une future capture du port de trace parallèle. La RP2350-Zero ne sort pas la broche RUN : le reset passe par le SWD.

Câblage, de la sonde vers la cible :

| Sonde | Cible |
| --- | --- |
| GP2 | SWCLK |
| GP3 | SWDIO |
| GND | GND |
| 5V | 5V (la cible est alimentée par la sonde) |
| GP7 à GP11 | GP1 à GP5 : TRACECLK, TRACEDATA0-3 (pas encore utilisés) |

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
```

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

## Trace : la FIFO de capture

La RP2350 n'a pas de broche SWO ni d'ETR. Son TPIU sort sur un port parallèle de 4 bits (GP1 à GP5) et alimente aussi une **FIFO de capture** interne, qu'un canal DMA vide en mémoire. `--etm-port etr` prend ce chemin sur la RP2350 :

- TPIU en port de 32 bits vers la FIFO, formateur actif ; canal DMA 15 en anneau sur le tampon du firmware (`__trace_buffer__`, 1 à 32 Ko, aligné sur sa taille), relancé à chaque reprise ;
- à l'arrêt : ETM coupés, TPIU vidé, anneau lu ; les trames sont séparées par ID : 2 pour le cœur 0, 3 pour le cœur 1 ;
- l'anneau garde la fin de l'exécution : à 150 MHz, l'ETM du cœur 0 sous FreeRTOS produit environ 1,3 Mo/s, la boucle du cœur 1 environ 12,5 Mo/s ; 32 Ko couvrent quelques millisecondes. Un anneau qui a tourné est un début perdu, dit (« tampons pleins »).

Deux entrées du funnel au plus : avec trois (ITM et ETM des deux cœurs), la FIFO déborde à toute exécution de plus de quelques dizaines de millisecondes, quel que soit le temps de maintien du funnel ; avec deux, jamais (mesuré jusqu'à 14,5 Mo/s). Avec la trace des deux cœurs, l'ITM est donc laissé de côté, et c'est dit.

**ITM** : `--swo-config` sans broche SWO passe par la même FIFO (ID 1), lue à chaque arrêt. Les paquets de synchronisation de l'ITM (TCR.SYNCENA) y sont coupés : ils font déborder la FIFO ; horodatage, exceptions et échantillons de PC restent. Sans paquets de synchronisation, un anneau qui a tourné commence au milieu d'un paquet : quelques erreurs ITM au début de cette exécution-là.

Le temps des tâches passe par le journal en RAM `gdbtrace_task_log` (lu en marche par OpenOCD), comme sans SWO.

Une exécution qui suit un reset (ou une programmation) n'a pas de trace : le runtime du Pico SDK remet le DMA à zéro au démarrage. GdbTrace le voit (canal effacé) et le dit (« exécution sans trace ») ; la programmation de la capture est refaite à la reprise suivante.

## Test sur carte

`tests/test_board_rp2350.py`, en `--batch`, par la session de `configs/rp2350-zero.yaml` (firmware construit par le test et programmé à la connexion) :

1. deux sessions, une par cœur, et les deux CTI programmés (un canal par cœur) ;
2. quatre Go de tous les cœurs jusqu'à un breakpoint du cœur 0, le premier depuis un breakpoint : chaque fois, le cœur 1 est arrêté avec lui par le CTI ;
3. la trace des deux cœurs par la FIFO : chaque flux décodé sans erreur, celui du cœur 0 finit juste avant le breakpoint, celui du cœur 1 dans sa boucle ; la première exécution, qui suit la programmation, sans trace et dite ; aucun débordement de la FIFO ;
4. le flux du cœur 0 décodé aussi par OpenCSD (si `.cache/opencsd`) : même chemin, instruction par instruction ;
5. reset, puis Go de tous les cœurs : les deux cœurs repartent (cœur 1 lancé, compteur qui avance, ticks de FreeRTOS) ;
6. un cœur seul : ITM et ETM du cœur 0 par la FIFO (deux entrées du funnel), sans débordement, port 31 de l'ITM décodé, temps des tâches par le journal en RAM.

La carte est trouvée seule : sonde debugprobe dans `/sys` (2e8a:000c), puis SYSINFO.CHIP_ID lu par OpenOCD. `GDBTRACE_RP2350_SERIAL` impose la sonde. Relevé : `tests/artifacts/board-rp2350.json`. Rien n'est écrit dans l'OTP.

```bash
.venv/bin/python -m pytest tests/test_board_rp2350.py --boards=require
```
