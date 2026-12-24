```bash
xvfb-run -a .venv/bin/python -m pytest
```

Les tests lancent QEMU (`mps2-an385`) avec le firmware de démo. Sans `DISPLAY`, les tests GUI sont ignorés.
Le client TCL OpenOCD est testé contre un faux serveur TCL, et contre un vrai OpenOCD lancé sans
sonde (`noinit`) s'il est installé ; les tests sur carte (ci-dessous) s'en servent sur la F746,
la F446 et la F072. Ce que chaque carte a validé, jalon par jalon :
[Validation sur carte](Jalons#validation-sur-carte). Restent à valider sur sonde réelle : le
port de trace parallèle et la MTB d'un M0+.
Les tests de RIOT et de Zephyr (`tests/test_riot.py`, `tests/test_zephyr.py`) sont ignorés tant
que leurs sources ne sont pas dans `.cache/` (`tools/fetch_riot.sh`, `tools/fetch_zephyr.sh` ;
Zephyr demande aussi `dtc`, `cmake` et `ninja`) ; ThreadX est dans le dépôt. La tâche suivie
(`tests/test_task_focus.py`) est éprouvée sous QEMU sur FreeRTOS et ThreadX, et derrière un gdb
simulé pour le chemin d'OpenOCD `--rtos` ; le contexte FPU, sur les démos `*-m4f.elf`
(`mps2-an386`).
Les tests ETM comparent notre décodeur à OpenCSD si `tools/build_opencsd.sh` a été lancé
(sinon ce test est ignoré) ; la trace ETM nécessite `pip install capstone` (extra `etm`).
`tests/test_dap.py` pilote l'adaptateur DAP par un client DAP en Python (sous-processus,
comme VS Code) sur la démo QEMU, FreeRTOS et un programme de l'hôte ; `tests/test_junit.py`
vérifie le rapport JUnit (cas réussis, en échec, en erreur) d'un vrai `--batch` ;
`tests/test_record.py` enregistre puis relit des captures (couverture, timing, événements et
pages égaux au décodage en mémoire) et relit une grande capture à mémoire bornée :
`GDBTRACE_TRACE_MB` en fixe la taille (0,1 Mo par défaut ; quelques minutes par Mo).
Les exemples de [Scripting Python](Scripting) et les liens entre pages (`tests/test_docs.py`)
se vérifient sur le sous-module `Documentations/`, ce wiki : sans lui (`git submodule update
--init`), ces tests sont ignorés.

## Tests sur carte (à chaque release)

```bash
tools/release_check.sh          # toute la suite ; une carte de test absente = échec
```

Chaque test sur carte lance la session de sa configuration (`configs/<carte>.yaml`, `--config`) :
les configurations sont ainsi validées sur les cartes, et `tests/test_config.py` vérifie
qu'elles redonnent exactement les arguments des sessions de test.

`tests/test_board_f746.py` teste l'application sur une **Nucleo-F746ZG** : le firmware de test
est construit depuis ce dépôt (`examples/nucleo-f746` : la démo FreeRTOS à 16 MHz, port
FreeRTOS ARM_CM7 r0p1) et flashé ; GdbTrace est lancé par son vrai point d'entrée, GUI compris,
avec le SVD, l'ETM et l'ITM par SWO (stall) et une variable tracée par le DWT. Trois phases
(arrêt sur `worker_step`, marche avec le profil, arrêt), et à chacune le contenu de toutes les
vues est relevé dans `tests/artifacts/board-f746.json` ; un test par vue vérifie ce qui doit
s'y afficher : source, registres, pile (fichier:ligne), Watch (et en direct), RTOS (piles,
tick en direct), périphériques du SVD, mémoire, vues selon l'OS, texte ITM, profil par SWO, variable
tracée, temps par tâche, liste de trace ETM, Timing, couverture.

`tests/test_board_n6.py` fait de même sur une **Nucleo-N657X0-Q** (STM32N6, Cortex-M55), par
ST-LINK_gdbserver et son relais : firmware `examples/nucleo-n6` chargé en RAM, ITM par le SWO,
ETM écrit en RAM par l'ETR, variable tracée par le DWT de l'ARMv8-M, vues en direct par le
relais ; en plus, le nombre de tours des boucles LE relevé dans la trace doit suivre le
firmware (`tests/artifacts/board-n6.json`).

`tests/test_board_f446.py` fait de même sur une **Nucleo-F446RE** (STM32F446, Cortex-M4F),
par OpenOCD : firmware `examples/nucleo-f446` flashé (la démo FreeRTOS à 16 MHz), ETMv3 et
ITM par SWO, l'ETM démarré à l'entrée de `worker_step` et arrêté à son retour (sans filtre,
l'ETMv3 prend toute la broche et le firmware reste bloqué dans l'attente de la FIFO de
l'ITM). En plus, le nombre de tours de la boucle de chaque appel doit suivre le firmware, et
un filtre par plage, en mode batch, doit donner la même trace brute qu'OpenCSD
(`tests/artifacts/board-f446.json`).

`tests/test_board_m0.py` fait de même sur les cartes ARMv6-M, chacune ses tests (`-k g070`,
`-k f072`) : **Nucleo-G070RB** (STM32G070RB, Cortex-M0+) et **Nucleo-F072RB** (STM32F072RB,
Cortex-M0), par OpenOCD : firmware `examples/nucleo-g070` ou `examples/nucleo-f072` flashé,
SVD, aucune trace (le cœur n'en a pas).
Les vues de trace (ITM, Trace, Couverture, Variables tracées, Temps des tâches) doivent dire
pourquoi ; le profil échantillonne `DWT_PCSR` ; et le run-control éprouve les comparateurs du
cœur : breakpoint à compteur, breakpoint à message (arrêts internes, un message par passage),
Go.Till sur une globale (watchpoint du DWT) (`tests/artifacts/board-g070.json`, `board-f072.json`).

Sur chaque carte, la session éprouve aussi les mesures et la puce (`extra`, `tests/boards.py`) :
- le chrono entre deux passages par `worker_step`, comparé au compte des ticks du noyau
  (`DWT_CYCCNT` ; SysTick sur la F072 et la G070), une pause de 1 s du débogueur non comptée ;
- le RTT lu en marche (port TCL d'OpenOCD ; relais de ST-LINK_gdbserver sur la N6) ;
- les tables ROM CoreSight et la MPU relue en entier (vue Système) ;
- les compteurs du DWT (F746, F446) ou de la PMU (N6) ;
- sur la N6, le monde sécurisé du M55 dans la vue Registres, si ST-LINK_gdbserver expose les
  registres bancaires ; les deux mondes par `tests/test_board_trustzone.py` (démo
  `examples/tz-n6` : pile, SAU, registres bancaires par DSCSR, SecureFault, pas à pas) ;
- sur la F746, la F446 et la N6, la trace enregistrée sur disque (`--trace-record`, en
  `--batch`) : flux complet et index, relu, la trace vue en direct ; une page du milieu,
  décodée depuis un point de reprise, est celle du décodage depuis le début ;
- si l'outil est installé : la flash de la F446 programmée par le FLM du pack
  Keil.STM32F4xx_DFP (extrait dans `~/.cache/arm/packs/Keil/STM32F4xx_DFP/<version>/`), la flash XSPI de la N6 par le chargeur externe de STM32CubeProgrammer
  (`MX25UM51245G_STM32N6570-NUCLEO.stldr`) ; sinon, ces tests sont ignorés.

- La carte est trouvée seule : sonde ST-LINK lue dans `/sys`, puis identité de la puce lue
  sans reset, par OpenOCD (F746, F446, G070, F072) ou par ST-LINK_gdbserver (N6, qu'OpenOCD
  0.12 ne connaît pas). `GDBTRACE_F746_SERIAL` / `GDBTRACE_F446_SERIAL` /
  `GDBTRACE_N6_SERIAL` / `GDBTRACE_G070_SERIAL` / `GDBTRACE_F072_SERIAL` imposent la sonde ;
  le SVD vient de
  STM32CubeIDE (`GDBTRACE_SVD_DIR` sinon).
- `pytest --boards=auto` (défaut) ignore ces tests sans la carte ; `--boards=require` les fait
  échouer ; `--boards=skip` les désactive.
- Le test remplace le firmware de la carte, et la laisse sans ETM ni stall.
- Les option bytes ne sont que lus. `GDBTRACE_OB_WRITE=1` écrit en plus un champ inoffensif
  (`DATA0` du F0, sinon `nRST_STDBY`), le vérifie après rechargement, puis remet l'ancienne
  valeur ([Option bytes](Option-bytes)).

`tests/test_board_faults.py` provoque de vraies fautes (`-k f746`, `-k f446`, `-k f072`, `-k n6`,
`-k rp2350`) : les démos `examples/faults` et `examples/terminal`, construites pour la carte
(`make cartes` ; par le Pico SDK dans `examples/rp2350` pour la RP2350), y sont flashées (en RAM
sur la N6), et la carte reçoit à la fin son firmware de test habituel. Sonde CMSIS-DAP de la
RP2350 : un seul mode, vector catch.
- Arrêt sur faute, après un reset, pour chaque faute de la démo : arrêt à l'entrée du
  gestionnaire, cause, fonction, ligne et adresse. Par OpenOCD, dans les deux modes de la
  ST-LINK : `hla_swd` (breakpoints) et `STLINK_DAP=1` (vector catch).
- Faute dans une tâche FreeRTOS du firmware de test : cadre lu sur la PSP.
- Vue Faute du GUI, atteinte par Break puis par l'arrêt sur faute.
- Semihosting servi par OpenOCD (F746, F446, F072), cible en marche : toutes les lignes, dans l'ordre.

`tests/test_board_rp2350.py` passe la **RP2350-Zero** (deux Cortex-M33, sonde debugprobe,
OpenOCD de Raspberry Pi), en `--batch`, par `configs/rp2350-zero.yaml` : une session par cœur,
arrêt synchrone par les CTI à chaque breakpoint du cœur 0, trace des deux cœurs par la FIFO de
capture (sans erreur, la fin au breakpoint ; le flux du cœur 0 identique à OpenCSD), reset avec
les deux cœurs relancés, puis un cœur seul avec l'ITM par la même FIFO (et une variable tracée
par le DWT) (`tests/artifacts/board-rp2350.json` ; [RP2350-Zero](RP2350-Zero#test-sur-carte)) ; puis
(`-k gui`, sous `xvfb-run`) la session GUI de la même configuration, toutes les vues relevées
(`tests/artifacts/board-rp2350-gui.json`). Avec `-k probe`, le
port de trace parallèle capturé par la sonde (firmware de la branche `feature/tpiu-capture`, démo à
30 MHz de `configs/rp2350-zero-probe.yaml`) : exécutions décodées sans erreur jusqu'au breakpoint,
identiques à OpenCSD, broches rendues à l'arrêt, firmware habituel remis ensuite
(`GDBTRACE_PROBE_WIDTH` : largeur câblée ; ignoré sans pyusb ni interface de capture).

`tests/test_board_rtos.py` passe les démos RTOS sur carte, une par paramètre :

```bash
tools/fetch_riot.sh; tools/fetch_zephyr.sh --stm32        # sources de RIOT, de Zephyr et de hal_stm32
xvfb-run -a .venv/bin/python -m pytest tests/test_board_rtos.py --boards=require
xvfb-run -a .venv/bin/python -m pytest tests/test_board_rtos.py -k riot-f446   # ou riot-f072, threadx-f446, zephyr-f446
```

RIOT, ThreadX et Zephyr sur la **Nucleo-F446RE** (tâche `fpu` en plus), RIOT sur la
**Nucleo-F072RB**. Chaque démo est construite par le test (`make -C examples/riot BOARD=nucleo-f446re`…, Zephyr
ignoré sans hal_stm32), puis flashée par sa session (`configs/<carte>-<rtos>.yaml` : OpenOCD avec `rtos: auto`, SVD, OS), qui
tourne par le vrai GUI : vues RTOS et Temps des tâches (journal en RAM) relevées à l'arrêt, en
marche et après (`tests/artifacts/board-<démo>.json`). Puis, cible arrêtée sur `worker_step` :
tâches, états, marques de pile, aucun débordement ; tâche suivie ; contexte FPU (F446) ;
`go_task` ; breakpoint limité à une tâche. Les threads qu'OpenOCD montre à gdb sont comparés aux
nôtres : le test exige l'égalité de ce qu'OpenOCD 0.12 lit juste et relève le reste
([RTOS et threads](RTOS-et-threads)). À la fin, la carte reçoit de nouveau son firmware de test
habituel.
