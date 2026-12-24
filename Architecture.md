Les modules du paquet `gdbtrace`, de l'interface gdb (GDB/MI) aux vues. Les règles de conception (threads, deux chemins vers la mémoire, trace) sont dans `CLAUDE.md` à la racine du dépôt.

```
gdbtrace/
  mcp.py                serveur MCP (stdio) : outils pour un agent, sur une BatchSession
  dap.py                adaptateur DAP (stdio) : VS Code, nvim-dap, Emacs, sur une BatchSession
  core/gdb_backend.py   pilote GDB/MI asynchrone (thread lecteur, jetons, événements)
  core/session.py       API haut niveau (run-control, mémoire, registres, varobjs ; breakpoints
                        à action et à compteur, Go.Till, Step.Till / Step.Change)
  core/target.py        serveurs gdb : QEMU, OpenOCD, ST-LINK_gdbserver, distant ; programme natif
  core/rsp_relay.py     relais RSP gdb ↔ serveur : mémoire en direct, reset avec reconnexion
  core/symbols.py       ELF/DWARF direct (pyelftools) : fonctions, table des lignes
  core/live.py          canal mémoire latéral (OpenOCD TCL, QEMU QMP) + LivePoller
  core/live_vars.py     disposition et décodage des variables sans gdb (Watch en marche)
  core/formats.py       formats d'affichage (décimal, hexa, octal, binaire, ASCII), comme gdb
  trace/datatrace.py    trace de données du DWT (Var.TRACE) : comparateurs, échantillons typés
  trace/tasktrace.py    temps par tâche par l'ITM : tranches, brut, net, chronologie
  trace/tasksegments.py trace par tâche : appels de l'écrivain du journal alignés sur ses entrées
  core/svd.py           parseur CMSIS-SVD (derivedFrom, dim, clusters, champs, énumérations)
  core/rtos/__init__.py registre des RTOS (détection, aiguillage) ; model.py : Task,
                        KernelObject, RtosSnapshot, débordement de pile communs
  core/rtos/freertos.py awareness FreeRTOS : disposition via DWARF, parcours des listes,
                        piles, objets du noyau, contexte et pile d'appels des tâches
  core/rtos/riot.py, threadx.py, zephyr.py   même contrat pour RIOT, ThreadX et Zephyr
  core/rtos/focus.py    tâche suivie : contexte d'une tâche suspendue chargé dans le cœur arrêté,
                        registres réels remis avant toute reprise ; go_task, pas d'une tâche
  trace/itm.py          décodeur ITM/DWT (instrumentation, PC, exceptions, data trace...)
  trace/tpiu.py         déformateur de trames TPIU
  trace/swo.py          sources SWO (TCP, fichier, capture enregistrée), session de trace, stats d'exceptions
  trace/record.py       trace sur disque : enregistrement (flux brut, index), relecture, pages
  trace/config.py       programmation ITM/DWT/TPIU (ou SWO CoreSight), commandes TPIU d'OpenOCD
  trace/chips.py        ce qui dépend de la puce : SWO, horloges de trace, funnel/ETF/ETR (STM32N6)
  trace/tmc.py          ETM écrit en RAM par l'ETR, lu en continu ou à l'arrêt
  trace/rpfifo.py       RP2350 : FIFO de capture du TPIU vidée en RAM par le DMA, lue à l'arrêt
  trace/rpprobe.py      RP2350 : port de trace parallèle capturé par une sonde debugprobe (USB), calibrage
  trace/profile.py      profil statistique et échantillonneur de PC
  trace/manager.py      capture SWO/ETM d'une session (GUI et batch)
  trace/etm/etm3.py     décodeur de paquets ETMv3 (Cortex-M)
  trace/etm/flow.py     reconstruction du flot d'exécution (paquets + code de l'ELF)
  trace/etm/image.py    image du code et classification Thumb-2 (capstone)
  trace/etm/encoder.py  encodeur ETMv3 (ETM simulé, tests)
  trace/etm/etm4.py     décodeur de paquets ETMv4 (Cortex-M7)
  trace/etm/flow4.py    flot ETMv4 : points de passage, exceptions, spéculation
  trace/etm/encoder4.py encodeur ETMv4 (ETM simulé, tests)
  trace/etm/qemu_log.py chemin réel depuis le journal QEMU
  trace/etm/trace.py    historique, flot d'appels ; alimente la base de couverture
  trace/coverage.py     base de couverture (E/N par adresse), lignes, fonctions, fusion
  trace/coverage_report.py  rapports HTML et LCOV
  trace/mtb.py          MTB des Cortex-M0+ : paquets, registres, décodeur, encodeur
  trace/coresight.py    tables ROM CoreSight : composants de la puce (ETM, CTI, PMU, TPIU…)
  core/mpu.py           régions de la MPU (ARMv7-M, ARMv8-M ; non sécurisée par l'alias)
  core/security.py      TrustZone : monde du cœur, SAU, pile à travers les deux mondes
  core/cores.py         plusieurs cœurs : processus du même serveur, autre serveur gdb
  core/cti.py           arrêt synchrone des cœurs par les CTI (un canal par cœur)
  core/caches.py        caches L1 (M7, M55) : géométrie, maintenance, lignes du M55, cohérence de la sonde
  core/optionbytes.py   option bytes des STM32 (F0, G0, F4, F7) : lecture décodée, écriture des champs sûrs
  core/arch.py          architecture de l'ELF (ARM, RISC-V) ; CSR et causes de trap RISC-V
  core/fault_riscv.py   fautes RISC-V (mcause, mepc, mtval) et arrêt sur faute
  core/flashalgo.py     chargeur de flash : FLM, .stldr exécutés sur la cible
  core/pack.py          CMSIS-Pack : puces, mémoires, SVD, algorithmes
  trace/mtb_capture.py  capture MTB (sonde, à chaque arrêt) et MTB simulée sous QEMU
  trace/etm/config.py   programmation ETM + TPIU (port parallèle ou SWO)
  trace/etm/cycles.py   modèle de cycles Cortex-M3/M4 (durées estimées)
  trace/timing.py       analyse temporelle : pile d'appels, durées, chronogramme
  trace/replay.py       retour arrière : instantanés, rejeu de la trace par Unicorn, positions
  trace/riscv_trace.py  trace simulée d'un cœur RISC-V (journal de QEMU, RV32C)
  core/scripting.py     API `gdbtrace` + console Python
  core/junit.py         rapport JUnit d'un script (--junit) : cas test_*, check()
  core/config.py        configurations de session (YAML) traduites en ligne de commande
  gui/                  fenêtre tkinter, vues détachables, pompe d'événements thread-safe ;
                        gui/config_dialog.py : boîte de dialogue d'une configuration
  gui/theme.py          thème ttkbootstrap (familles, clair et sombre), palette des vues, repli sans lui
  gui/commands.py       registre des commandes et des raccourcis ; palette.py, shortcuts.py
  gui/dialogs.py, filedialog.py   boîtes de dialogue et sélecteur de fichiers au thème
  gui/highlight.py, hover.py      vue Source : coloration, valeur au survol
  views/                Accueil, Fichiers, Source, Désassemblage, Registres, Mémoire, Watch, Périphériques, RTOS,
                        Threads, Pile, Breakpoints, Console, ITM, Profil, Trace, Timing, Couverture
examples/
  firmware/             firmware de démo Cortex-M3 (SysTick 1 kHz, timer CMSDK)
  freertos/             firmware de démo FreeRTOS V11.3.3 (noyau MIT inclus) : 7 tâches,
                        queue, mutex, sémaphore, timer logiciel ; freertos-m4f.elf (mps2-an386, tâche fpu)
  riot/                 démo RIOT (sources par tools/fetch_riot.sh) : micro:bit, Nucleo-F446RE, F072RB
  threadx/              démo ThreadX (noyau v6.4.2 inclus) : mps2-an385, mps2-an386, Nucleo-F446RE
  zephyr/               démo Zephyr (sources par tools/fetch_zephyr.sh) : mps2/an385, an386, Nucleo-F446RE
  common/               code partagé des démos : RTT, tâche fpu (gdbtrace_fpu.c), cache_probe
  m0plus/               la démo compilée pour Cortex-M0+ (QEMU microbit), tampon MTB réservé ;
                        freertos.elf : la démo FreeRTOS de nucleo-g070 sur la même machine
  nucleo-g070/          firmware de test sur carte : la démo FreeRTOS, port ARM_CM0 (V11.3), 16 MHz
  nucleo-f072/          la même démo pour Nucleo-F072RB (Cortex-M0, 8 MHz, 16 Ko de RAM)
  nucleo-f746/          firmware de test sur carte : la démo FreeRTOS, port ARM_CM7 r0p1
  nucleo-n6/            firmware de test sur carte : la démo FreeRTOS, port ARM_CM55_NTZ, en RAM,
                        boucles ARMv8.1-M (lob.c), tampon de l'ETR réservé
  svd/mps2-an385.svd    SVD de démo (SysTick, SCB, TIMER0/1, UART0)
configs/                configurations OpenOCD (.cfg) et de session (.yaml) : démos, cartes de test
  scripts/demo.py       exemple de script
  scripts/rtos.py       exemple de script FreeRTOS
```

tkinter n'est pas thread-safe. Le lecteur gdb, la console et les actions longues tournent donc dans
des threads qui passent par `EventPump.post()`, et la boucle tkinter exécute ces appels via `after()`.
Après un arrêt, seules les vues à l'écran (onglet choisi, fenêtre flottante) sont rafraîchies tout
de suite ; les autres le sont ensuite, une par appel de la pompe, qui rend la main à Tk entre deux.
Tout rafraîchir d'un seul tenant figeait l'interface près d'une seconde sur la Nucleo-F446RE (vues
RTOS, Pile, Trace, Source cachées) ; c'est désormais un quart de seconde au plus. Une vue cachée
n'est pas rafraîchie si la cible est repartie entre-temps (l'arrêt suivant s'en charge), et attend
la fin d'une programmation de la flash.
