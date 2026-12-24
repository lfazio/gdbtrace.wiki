Cœurs ARMv8-M à extension de sécurité (TrustZone : Cortex-M23, M33, M35P, M55, M85) et puces à
plusieurs cœurs. Démos sous QEMU, sans matériel : `examples/tz-an505` (deux mondes) et
`examples/multicore-an521` (deux Cortex-M33) ; sur carte : `examples/tz-n6` (deux mondes sur le
Cortex-M55 d'une [Nucleo-N657X0-Q](Nucleo-N657X0-Q)).

## TrustZone

### La démo sous QEMU

`examples/tz-an505` (QEMU `mps2-an505`, Cortex-M33) a deux images :

- `secure.elf`, le monde sécurisé, chargé par QEMU au reset : il rend non sécurisées une partie
  des SSRAM (MPC), déclare au SAU le code et la RAM non sécurisés et la zone NSC des veneers,
  puis démarre le monde non sécurisé (BLXNS) ;
- `nonsecure.elf`, le monde non sécurisé : il appelle en boucle `secure_add`, fonction d'entrée
  du monde sécurisé, par son veneer (instruction SG en zone NSC), et un tour sur huit
  `secure_visit`, qui rappelle le monde non sécurisé (`ns_callback`, NS → S → NS) ; `ns_main`
  appelle aussi `secure_add` par un pointeur (`blx r3`).

```bash
make -C examples/tz-an505
.venv/bin/python -m gdbtrace examples/tz-an505/secure.elf --machine mps2-an505 \
    --qemu-load examples/tz-an505/nonsecure.elf --add-symbols examples/tz-an505/nonsecure.elf
```

`--qemu-load ELF` fait charger une autre image par QEMU (`-device loader`, rechargée à chaque
reset) ; `--add-symbols ELF` en donne les symboles à gdb. Dans une configuration :
`serveur.qemu-load` (liste) et `cible.add-symbols`.

`ns_fault_kind` à 1 (écrit après l'arrivée dans `ns_main`) fait appeler au monde non sécurisé
une adresse sécurisée qui n'est pas une entrée : SecureFault INVEP.

### La démo sur carte (STM32N6)

`examples/tz-n6` fait de même sur le Cortex-M55 d'une Nucleo-N657X0-Q, chargé en RAM par
ST-LINK_gdbserver. Le monde sécurisé (`tz-n6.elf`) porte l'image non sécurisée (`nonsecure.elf`,
à 0x24100000) ; il :

1. rend non sécurisés les 512 premiers Ko de l'AXISRAM2 par son pare-feu, RISAF3 (au reset, toute
   la mémoire est sécurisée) ;
2. coupe **toutes** les régions du SAU : la ROM de démarrage en laisse cinq actives, et une
   adresse couverte par deux régions est sécurisée (la pile non sécurisée faisait une faute à
   son premier `push`) ;
3. déclare au SAU les veneers (NSC), la RAM non sécurisée et les périphériques ;
4. pose VTOR_NS et la pile non sécurisée, puis démarre le monde non sécurisé (BLXNS).

Le non sécurisé appelle en boucle `secure_add` et, tous les huit tours, `secure_visit`, qui le
rappelle (`ns_callback` : NS → S → NS). `ns_fault_kind` : 1 appelle une adresse sécurisée qui
n'est pas une entrée (INVEP), 2 lit la mémoire sécurisée (AUVIOL, adresse dans SFAR).

L'édition de liens se fait en deux temps, comme dans un vrai projet : le monde sécurisé seul
donne la bibliothèque d'import des veneers (`--out-implib`), liée au non sécurisé ; le monde
sécurisé, refait avec l'image non sécurisée, garde les mêmes adresses de veneers
(`--in-implib`, vérifié par le Makefile). En une seule édition, GNU ld fait pointer les appels
du non sécurisé sur la fonction elle-même, pas sur son veneer : SecureFault INVEP au premier
appel.

```bash
make -C examples/tz-n6
.venv/bin/python -m gdbtrace --config configs/nucleo-n657x0-q-tz.yaml --stlink SN
```

### État du cœur

À chaque arrêt, GdbTrace dit dans quel monde est le cœur :

- **barre d'état** : « S » (sécurisé) ou « NS » à côté de l'état ;
- **vue Registres** : ligne « état » (monde, mode, pile en service, et d'où vient
  l'information), puis les registres bancaires groupés **Sécurisé** (`msp_s`, `psp_s`,
  `msplim_s`, `psplim_s`, `control_s`, `primask_s`, `basepri_s`, `faultmask_s`) et
  **Non sécurisé** (`_ns`) ; CONTROL décodé (privilège, pile, FPCA, SFPA).

Le monde vient de DSCSR.CDS (0xE000EE08) ; QEMU le lit toujours à 0. GdbTrace compare donc
d'abord `sp` aux pointeurs de pile bancaires (dans le monde courant, `sp` est l'un d'eux) ;
DSCSR départage s'ils sont égaux.

### Pile à travers les deux mondes

gdb s'arrête au changement de monde :

- **arrêté dans le sécurisé, appelé par le non sécurisé** : gdb donne le premier cadre non
  sécurisé, puis s'arrête (« previous frame inner to this frame » : les deux piles ne sont pas
  ordonnées) ;
- **arrêté dans le non sécurisé, appelé par le sécurisé** : gdb s'arrête au pseudo-cadre
  FNC_RETURN (0xFEFFFFFF) sans lire la pile sécurisée.

La vue Pile, `gdbtrace.bt()` et l'outil MCP `security` donnent la pile entière, chaque cadre
avec son monde (colonne **Monde**) et les changements de monde annotés :

```
#0 [S] 1000004a secure_add secure.c:43
#1 [NS] 0020005a ns_step nonsecure.c:20  (appel depuis le monde non sécurisé (SG))
#2 [NS] 00200092 ns_main nonsecure.c:32
#3 [NS] 00200144 NS_Reset_Handler nonsecure.c:54
#4 [NS] feffffff <signal handler called>   (retour vers le monde sécurisé (FNC_RETURN))
#5 [S] 10000300 __gnu_cmse_nonsecure_call …  (appelant sécurisé (cadre FNC_RETURN à 0x380fff20))
#6 [S] 10000212 start_nonsecure secure.c:90
#7 [S] 10000250 main secure.c:95
```

Pour dérouler l'autre côté, GdbTrace écrit dans le cœur les registres du cadre où gdb s'est
arrêté, avec le pointeur de pile de l'autre monde, demande la pile à gdb, puis remet les
registres. L'appelant sécurisé d'un appel BLXNS est pris dans le cadre FNC_RETURN, en haut de la
pile sécurisée. Arrêté dans le non sécurisé, QEMU refuse au débogueur la mémoire sécurisée :
GdbTrace la lit par le moniteur de QEMU (espace physique), et ne donne que le premier cadre
sécurisé ; ST-LINK_gdbserver la lit, la pile est donnée en entier.

- **ARMv8.1-M** (M55, M85) : GCC n'appelle pas le non sécurisé par `__gnu_cmse_nonsecure_call`
  mais par une séquence en ligne (`stmdb sp!, {r4-r11}`, `sub sp, #n`, `vlstm`, `clrm`,
  `blxns`), sans information de déroulement : GdbTrace la reconnaît avant l'adresse de retour
  et reprend r4-r11 de l'appelant dans la pile sécurisée.
- **Gestionnaire sécurisé qui a interrompu le non sécurisé** (SecureFault) : le cadre
  FNC_RETURN est au MSP_S de l'entrée du gestionnaire, pas au MSP_S courant (le gestionnaire a
  empilé ses registres).
- Une adresse de retour lue dans la pile sécurisée doit être dans le code des ELF de la session
  et suivre un BLXNS ; sinon la pile s'arrête là, en le disant (« cadre FNC_RETURN
  introuvable »). Sur une STM32N6, une lecture par la sonde à une adresse sans mémoire a bloqué
  le port d'accès du cœur jusqu'à une coupure de l'alimentation.

### SAU, MPU, fautes

- **Vue Système, onglet SAU** : SAU_CTRL (activé, ALLNS), nombre de régions, chaque région
  (début, fin, NS ou NSC ; « — » pour la taille d'une région coupée sans bornes). La sonde
  accède au SCS dans l'état courant du cœur : arrêté dans le non sécurisé, GdbTrace choisit le
  banc sécurisé par DSCSR.SBRSEL (remis ensuite) et lit le SAU (N6) ; si le serveur n'écrit pas
  DSCSR (QEMU), le SAU est lu à 0 depuis le non sécurisé, et c'est dit. Sous QEMU 8.2, le
  débogueur ne peut pas choisir la région (SAU_RNR) : seule celle que le firmware a choisie en
  dernier est décodée, la note le dit ; QEMU 11 l'accepte, toutes les régions le sont.
- **Vue Système, onglet MPU** : la MPU du monde courant ; la case **MPU non sécurisée** la lit
  par le banc non sécurisé (DSCSR.SBRSEL), ou par l'alias du SCS (0xE002ED90) depuis le monde
  sécurisé quand DSCSR ne s'écrit pas (QEMU). La sonde de la N6 lit cet alias à 0 dans les deux
  états : sans DSCSR, la MPU et le CFSR non sécurisés y seraient vides.
- **Vue Faute** : SFSR et SFAR décodés (SecureFault : INVEP, INVIS, INVER, AUVIOL, INVTRAN…),
  CFSR du monde non sécurisé (`CFSR_NS`, banc non sécurisé), monde du cœur ; le cadre empilé est lu
  sur la pile du monde interrompu (EXC_RETURN.S : `MSP_NS` pour une SecureFault venue du non
  sécurisé). INVEP : le PC empilé est l'adresse appelée, l'appelant est donné.

### Pas à pas

Le pas à pas traverse la séquence d'appel du non sécurisé (CLRM, BLXNS) et revient par
FNC_RETURN. Il est fait par le serveur : ST-LINK_gdbserver le sait faire sans l'annoncer, et
gdb pas à pas alors en logiciel, d'après son propre décodeur, qui lit CLRM (ARMv8.1-M) comme un
LDM qui charge le pc ; le cœur partait et ne s'arrêtait plus. Le relais de GdbTrace l'annonce
(voir [Nucleo-N657X0-Q](Nucleo-N657X0-Q)).

Aux changements de monde, gdb seul se trompe (sous QEMU comme sur carte) ; GdbTrace fait ces
pas lui-même, chacun une seule reprise vue de l'extérieur (vues, scripts, MCP, DAP) :

| Pas | gdb seul | GdbTrace |
|---|---|---|
| **Step** sur l'appel d'une fonction d'entrée, depuis le non sécurisé | l'enjambe (stub de l'éditeur de liens et veneer sans ligne) | s'arrête après son prologue |
| **Step** sur un appel du non sécurisé, depuis le sécurisé | s'arrête dans `__gnu_cmse_nonsecure_call` (ARMv8.0-M) ou à la première adresse de la fonction (BLXNS en ligne) | s'arrête après le prologue de la fonction non sécurisée |
| **Step.Over** sur un appel BLXNS en ligne (ARMv8.1-M) | s'arrête dans la fonction non sécurisée appelée | passe l'appel, s'arrête à la ligne suivante |
| **Finish** dans une fonction non sécurisée appelée par le sécurisé | QEMU : « Cannot find the caller frame » ; sur carte, la cible repart sans fin | revient dans l'appelant sécurisé |

Comment :

- **Step** depuis le non sécurisé : les appels du reste de la ligne (`bl`) sont suivis dans le
  code des ELF à travers les stubs (`ldr.w pc, [pc]` et son littéral, `b.w`) jusqu'au veneer
  (`sg`, puis `b.w` vers `__acle_se_…`) ; un breakpoint masqué après le prologue de chaque
  fonction d'entrée trouvée, puis le Step de gdb, qui s'arrête dessus. Appel par registre
  (`blx rN`, pointeur de fonction) : un breakpoint masqué sur le `blx` ; arrivé là, le registre
  dit si l'appel va à une fonction d'entrée, et le Step continue.
- **Step.Over** et **Finish** : l'adresse de retour dans le sécurisé et le sp sécurisé au
  retour sont pris dans le cadre FNC_RETURN (comme pour la pile) ; Go jusqu'à elle (breakpoint
  masqué conditionné par `$sp`, pour un appel récursif), puis la fin de la ligne (Step.Over) ou,
  dans `__gnu_cmse_nonsecure_call`, le Finish de gdb vers l'appelant. Le retour d'un BLXNS en
  ligne est au milieu de la ligne de l'appel : Finish s'y arrête, comme après tout appel. Cadre
  FNC_RETURN illisible : Finish refusé, en le disant (jamais celui de gdb, qui ne reviendrait pas).
- Un breakpoint de l'utilisateur rencontré en route arrête le pas, là où il est.
- Seulement si le code des ELF de la session change de monde (veneers SG, ou une instruction
  BLXNS) : sinon Step et Step.Over sont ceux de gdb, sans requête de plus.

### En script

```python
st = gdbtrace.security()      # « état : sécurisé, Thread, pile MSP_S (pile : sp = msp_s) »
st.label, st.banked["msp_ns"]
gdbtrace.sau()                # régions du SAU
gdbtrace.stack()              # [WorldFrame(frame, world, note)]
gdbtrace.mpu(nonsecure=True)  # MPU non sécurisée
```

## Plusieurs cœurs

### Déclarer les cœurs

`--core NOM[=SOURCE][,ELF]`, répétable (clé `cible.coeurs` d'une configuration, champ Cœurs de
sa boîte de dialogue) :

| Forme | Cœur |
| --- | --- |
| `--core NOM` | le cœur de la session, nommé (défaut : « cœur 0 ») |
| `--core NOM=N` | le processus N du même serveur gdb : QEMU présente chaque cluster d'une machine comme un processus (`mps2-an521` : le second Cortex-M33 est le processus 2) |
| `--core NOM=HÔTE:PORT` | un autre serveur gdb : second port d'un OpenOCD qui sert deux cœurs (3334), un autre ST-LINK_gdbserver… |
| `,ELF` | les symboles du cœur (défaut : l'ELF de la session) |

```bash
make -C examples/multicore-an521
.venv/bin/python -m gdbtrace examples/multicore-an521/multicore.elf --machine mps2-an521 \
    --core cpu0 --core cpu1=2
# STM32H7 à deux cœurs, OpenOCD sur 3333 (M7) et 3334 (M4) :
.venv/bin/python -m gdbtrace cm7.elf --openocd board.cfg --core cm7 --core cm4=127.0.0.1:3334,cm4.elf
# RP2350 (deux Cortex-M33), OpenOCD de Raspberry Pi sur 3333 et 3334 :
.venv/bin/python -m gdbtrace --config configs/rp2350-zero.yaml
```

Sur carte : la [RP2350-Zero](RP2350-Zero), deux Cortex-M33 servis par OpenOCD chacun sur son
port.

### Comment ils se pilotent

- **Cœurs d'un même serveur** : un seul gdb, chaque cœur est un « inférieur ». Un arrêt (d'un
  breakpoint de n'importe quel cœur) les arrête tous, Go les relance tous ; un pas n'avance que
  le cœur choisi. À l'arrêt, le cœur qui s'est arrêté devient le cœur choisi ; après Break, le
  cœur choisi le reste.
- **Cœurs d'autres serveurs** : ni QEMU ni OpenOCD n'ont le mode non-stop qu'exigerait un seul
  gdb pour deux connexions ; chaque cœur a sa session gdb. Go, Break et les pas visent le cœur
  choisi ; Run › **Go (tous les cœurs)** et **Break (tous les cœurs)** les visent tous. Un cœur
  que le firmware d'un autre remet à zéro (RP2350 : `multicore_launch_core1`) repart sans que
  son serveur le dise à son gdb : GdbTrace le voit à DHCSR (débogage actif, cœur en marche),
  avant chaque reprise et après chaque arrêt du cœur de la session, et relance sa session pour
  qu'elle le montre en marche (dit).
- **Interface** : le sélecteur **Cœur** de la barre d'état (avec l'état de chaque cœur) choisit
  le cœur que montrent les vues (registres, pile, source, variables, mémoire).
- **Trace** : chaque cœur a sa trace d'instructions (section suivante) ; l'ITM, la MTB, le
  chrono, les compteurs, le retour arrière et la trace sur disque restent ceux du cœur de la
  session.

### Trace de plusieurs cœurs par le funnel

Sur une puce à plusieurs cœurs, l'ETM de chaque cœur passe par le même funnel CoreSight puis le
même TPIU : les flux sont mêlés dans les trames, chacun sous son **ID de trace**. GdbTrace en
donne un par cœur : **2** pour le cœur de la session, puis **3, 4…** dans l'ordre des
`--core`. Le déformateur sépare les flux et chaque ID va au décodeur de son cœur, dans son
propre fil ; le dernier élément de chacun est validé à l'arrêt.

- **Sur matériel** (ETM par le TPIU : SWO formaté, port parallèle, FIFO de capture de la
  RP2350) : l'ETM d'un cœur servi par un autre serveur gdb est programmé par sa propre session,
  avec son ID, sans toucher au TPIU (que programme le cœur de la session). Sur la RP2350, les
  deux flux arrivent dans le même anneau en RAM, lu à chaque arrêt ; l'ETM d'un cœur encore en
  marche à la lecture (sans arrêt croisé) est coupé là, et sa trace porte un trou.
  Validé sur la [RP2350-Zero](RP2350-Zero) : les deux flux sans erreur, celui du cœur 0 identique
  à OpenCSD.
- **Sous QEMU** (`--etm-sim`, cœurs d'un même serveur) : QEMU tourne en `-accel
  tcg,…,thread=single`, pour que son journal ne mêle pas les instructions des CPU ; le chemin
  de chaque CPU est encodé à part, puis les flux sont entrelacés en trames TPIU et séparés par
  le même déformateur que sur une puce. OpenCSD, à deux sources sur ce tampon, retrouve les deux
  chemins (`tests/test_funnel.py`). Un cœur d'un autre serveur (son propre QEMU) n'a pas de
  trace simulée : c'est dit.
- **Les vues et l'API** montrent la trace du cœur choisi (sélecteur Cœur, `gdbtrace.core()`,
  outil MCP `core`) : Trace.List, flot d'appels, couverture, timing.

```bash
.venv/bin/python -m gdbtrace examples/multicore-an521/multicore.elf --machine mps2-an521 \
    --core cpu0 --core cpu1=2 --etm-sim
# cœur cpu1 : trace d'instructions, ID 3 (CPU 1 de QEMU)
```

Sur une RP2350, le funnel ne prend que deux entrées sans faire déborder la FIFO de capture :
avec la trace des deux cœurs, l'ITM est laissé de côté ([RP2350-Zero](RP2350-Zero#trace--la-fifo-de-capture)).
Un autre cœur qui tourne sans arrêt croisé (Go du cœur affiché seul, CTI non armés) reste hors
du funnel pendant l'exécution : il ne s'arrêtera pas avec le cœur de la session, et sa trace
recouvrirait la sienne dans l'anneau ; c'est dit.

### Arrêt synchrone par les CTI

Par gdb, l'arrêt des autres cœurs est logiciel : ils exécutent encore des milliers
d'instructions. `gdbtrace.cti_sync()` (cœurs arrêtés) programme les CTI (Cross Trigger
Interface) trouvés dans les tables ROM : l'arrêt d'un cœur devient une demande d'arrêt pour les
autres, à quelques cycles près.

- **Un canal par cœur** (quatre au plus) : le cœur k émet son arrêt sur le canal k, et reçoit
  ceux des autres canaux. Avec un seul canal partagé, un cœur se redemandait l'arrêt à lui-même.
- **Demande verrouillée** : sur le CTI, la demande d'arrêt reste posée jusqu'à son acquittement
  (CTIINTACK), et un cœur dont la demande est posée ne fait même pas un pas. Go de tous les
  cœurs : d'abord, chaque cœur arrêté sur un breakpoint fait un pas pour le quitter (sinon
  l'impulsion du pas de gdb arrêterait les autres), puis toutes les demandes sont acquittées,
  puis les cœurs repartent. Le serveur ne doit rien acquitter lui-même à une reprise (un
  événement `resume-start` d'OpenOCD effacerait l'arrêt demandé par un cœur reparti juste
  avant).
- **Arrêt d'un seul cœur** (Go d'un seul cœur, breakpoint à condition, arrêt interne) : un arrêt
  que GdbTrace n'a pas demandé et que seul le CTI explique (aucun autre cœur vraiment arrêté
  dans les 0,3 s) est acquitté, et le cœur repart sans rien montrer.
- **Break de tous les cœurs** : seul le premier cœur est interrompu, les autres sont arrêtés par
  leur CTI (un cœur encore en marche après une seconde est interrompu lui aussi). Interrompre un
  cœur que son CTI vient d'arrêter, avant que le serveur l'ait vu, l'arrêtait de nouveau à sa
  reprise suivante (OpenOCD sur la RP2350) : deux arrêts que chaque cœur prenait pour l'arrêt
  interne de l'autre.
- Les CTI gardent leur programmation à un reset système ; ils sont désarmés à la déconnexion,
  et ceux qu'une session précédente aurait laissés armés le sont à la connexion. En fin de
  session, ceux de tous les cœurs le sont ensemble, avant de les déconnecter (la déconnexion
  d'un cœur l'arrête ; armé, son CTI arrêterait les autres) ; avec `--go`, tous les cœurs
  repartent et restent en marche.

Validé sur la [RP2350-Zero](RP2350-Zero) (deux Cortex-M33, OpenOCD) : à chaque breakpoint
d'un cœur, l'autre est arrêté avec lui. QEMU n'a pas de CTI (`cti_sync` le dit).

### En script et par le MCP

```python
gdbtrace.cores()              # « * cpu1  arrêté  processus 2 du même serveur »
gdbtrace.core("cpu0")         # le cœur des commandes suivantes et de la trace affichée
gdbtrace.go_all(); gdbtrace.halt_all()
gdbtrace.cti_sync()
```

Outil MCP `core` : sans `name`, la liste ; avec `name`, le cœur choisi.
