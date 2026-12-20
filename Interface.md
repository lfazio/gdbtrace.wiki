La fenêtre principale range 26 vues en quatre zones à onglets, sous un menu, une barre d'outils et au-dessus d'une barre d'état. Chaque vue se détache ou se déplace, et la disposition est gardée d'une session à l'autre. L'interface est claire ou sombre ([Thème](#thème)), et tout se commande aussi au clavier ([Palette](#palette-de-commandes), [Raccourcis](#raccourcis-clavier)).

## Accueil

Lancé sans ELF ni configuration, GdbTrace s'ouvre sur la vue **Accueil**, en tête de la zone du code ; elle laisse la place à la vue Source dès qu'une session démarre. Elle montre :

- **Démarrer** : ouvrir ou créer une configuration, ouvrir un ELF, palette de commandes ;
- **Configurations récentes** : nom, ELF et serveur lus dans le YAML, date, chemin. Ouvrir (ou double-clic) la charge sans connecter, Connecter lance la session, Retirer de la liste n'efface pas le fichier ;
- **ELF récents** : Lancer (ou double-clic) démarre une session aux options par défaut : QEMU pour un ELF Cortex-M ou RISC-V, gdb pour un programme de l'hôte. Avec une cible déjà connectée, l'ELF y est programmé ;
- **Environnement** : les outils trouvés (✓) ou non (✗) dans le PATH, gdb, QEMU, OpenOCD, ST-LINK_gdbserver, compilateur. Un bilan plus complet : `python -m gdbtrace.mcp --check`.

Un fichier disparu reste dans sa liste, grisé.

## Run-control

| Commande | Raccourci | Bouton | Effet |
| --- | --- | --- | --- |
| Go | `F5` | Go | lance la cible |
| Break | `F8` | Break | arrête la cible |
| Step | `F11` | Step | une ligne source, en entrant dans les fonctions |
| Step Over | `F10` | Over | une ligne source, par-dessus les appels |
| Step Out (Go.Return) | `Maj+F11` | Out | jusqu'au retour de la fonction |
| Step instruction | `F7` | Asm | une instruction |
| Go jusqu'au curseur | `Ctrl+F10` | — | jusqu'à la ligne (ou l'instruction) du curseur, par un breakpoint masqué, retiré à la reprise suivante ; un autre breakpoint arrête avant, comme pour Go |
| Placer le PC au curseur | — | — | la ligne du curseur devient la prochaine exécutée ; hors de la fonction courante, une confirmation est demandée (la pile ne correspondra plus) |
| Reset | — | Reset | reset de la cible, arrêtée au vecteur de reset (programme natif : relancé au début de `main`) |
| Go.Till, Step.Till / Step.Change | menu Run | — | voir la page [Breakpoints, Go.Till et Step.Change](Breakpoints) |

Les raccourcis sont ceux par défaut ; ils se changent ([Raccourcis clavier](#raccourcis-clavier)). Les boutons de la barre d'outils sont des icônes ; l'infobulle de chacun donne son nom et le raccourci courant.

## Menus

- **Fichier** : Programmer un ELF… (`Ctrl+O`, aussi une image HEX, S-record ou binaire), Reprogrammer l'ELF courant (`Ctrl+R`), ELF récents, Exécuter un script…, Charger un SVD…, Ajouter des symboles…, Enregistrer le layout, Déconnecter, Quitter.
- **Édition** : Chercher… (`Ctrl+F`), Aller à la ligne… (`Ctrl+G`), Aller à la définition (`F12`), Position précédente / suivante (`Alt+Gauche`, `Alt+Droite`), Breakpoint au curseur (`F9`) ([Vue Source](#vue-source)).
- **Configuration** : Nouvelle…, Ouvrir…, Récentes, Modifier…, Enregistrer (`Ctrl+S`), Enregistrer sous…, Connecter, Fermer ([Lancer GdbTrace](Lancer-GdbTrace)).
- **Run** : les commandes ci-dessus, Go et Break de tous les cœurs, Go.Till, Step.Till / Step.Change, Arrêt sur faute, Remettre le chrono à zéro.
- **Trace** : ETM par SWO…, ETM par l'ETR (RAM, STM32N6), Filtre de trace ETM…, Arrêter la capture.
- **Vues** : ouvre n'importe quelle vue dans une nouvelle fenêtre.
- **Affichage** : Palette de commandes… (`Ctrl+Maj+P`), Raccourcis clavier…, Thème, Sombre.

## Palette de commandes

`Ctrl+Maj+P` ouvre une ligne de saisie : quelques lettres suffisent, dans l'ordre, sans casse ni accents (« regis » → Vue : Registres). `Haut` / `Bas` choisissent, `Entrée` exécute, `Échap` ou un clic ailleurs ferme. Sans rien taper, les dernières commandes utilisées viennent en tête. On y trouve :

- toutes les commandes des menus, avec leur raccourci, et les thèmes ;
- les vues : « Vue : … » montre la vue, « … (nouvelle fenêtre) » l'ouvre à part ;
- les configurations et les ELF récents ;
- après `@`, les symboles de l'ELF, avec fichier:ligne : `@worker` ouvre la source d'une fonction (son désassemblage sans source, cible arrêtée) et ajoute une variable à la vue Watch.

## Raccourcis clavier

**Affichage › Raccourcis clavier…** liste toutes les commandes avec leur raccourci et un filtre. **Modifier…** (ou double-clic) attend la combinaison ; `Suppr` la retire, `Échap` annule. Si une autre commande l'a déjà, GdbTrace demande avant de la lui prendre. **Par défaut** et **Tout réinitialiser** reviennent en arrière ; rien ne s'applique avant OK. Sans `Ctrl` ni `Alt`, seules les touches `F1` à `F35` sont acceptées : une lettre agirait aussi dans les champs de saisie.

Les raccourcis changés sont gardés dans le layout, les autres suivent les défauts de la version installée.

## Vue Source

| Pour | Faire |
| --- | --- |
| poser, retirer un breakpoint | double-clic sur la ligne, ou `F9` sur la ligne du curseur |
| chercher dans le fichier | `Ctrl+F` : toutes les occurrences sont marquées ; `Entrée` suivante, `Maj+Entrée` précédente, case **Casse**, `Échap` ferme. Dans la vue Trace, `Ctrl+F` mène à son champ Chercher |
| aller à une ligne | `Ctrl+G` |
| aller à la définition | `F12` sur le nom cliqué (ou sélectionné) : fonction, variable, typedef, struct, union, enum, énumérateur. Plusieurs définitions (une `static` par fichier) : choix dans une liste, celle du fichier courant d'abord |
| revenir d'un saut | ◀ et ▶ de la barre, ou `Alt+Gauche` / `Alt+Droite` : les 50 dernières positions quittées ; le suivi du PC n'en ajoute pas |
| lire une valeur | laisser le pointeur sur un nom : valeur et type. `p->champ`, `t[2].x` se lisent en entier, et une sélection s'évalue si elle ne change rien |
| agir sur une ligne | clic droit, ou `Maj+F10` |

Le code C et l'assembleur sont colorés. Une ligne qui porte un breakpoint est teintée, la ligne du curseur aussi ; **Suivre PC** décoché, la vue ne bouge plus à l'arrêt.

**Survol** : rien n'est évalué qui puisse changer la cible (ni appel de fonction, ni affectation, ni `++`). Cible arrêtée, la valeur vient de gdb. Cible en marche, seules les globales se lisent, par le canal mémoire ; celles survolées une première fois à l'arrêt sont décodées selon leur type, les autres montrées en hexadécimal. Dans le Désassemblage, le survol d'un registre donne sa valeur à l'arrêt.

**Menu contextuel** (Source et Désassemblage) : Breakpoint ici, Breakpoint avec options…, Go jusqu'ici, Placer le PC ici, Ajouter au Watch, Afficher en mémoire, Aller à la définition, Désassemblage de la ligne (ou Source de l'instruction), Chercher la ligne dans la trace (recherche `ligne main.c:42` de la vue Trace), Copier. Ce qui demande une cible arrêtée est grisé en marche.

**Marge** : la liste de la barre choisit ce que la marge de la Source et du Désassemblage montre ; elle vaut pour les deux vues.

| Marge | Ce qu'elle montre | Vient de |
| --- | --- | --- |
| Rien | les breakpoints et les numéros de ligne seulement | — |
| Couverture | ✔ ligne entièrement couverte, ½ en partie, ✘ jamais (la case « Annoter » de la vue Couverture fait de même) | trace d'instructions |
| Exécutions | en fin de ligne, le nombre d'exécutions (`◂ 1 234×`) ; la marge est d'autant plus chaude qu'il est grand (trois niveaux, échelle logarithmique) | trace d'instructions |
| Profil | en fin de ligne, la part des échantillons (`◂ 12,5 %`), même échelle de chaleur | [profil](Trace-SWO-et-ITM) |

Pour une ligne, « Exécutions » est le plus grand compte de ses instructions : le corps d'une boucle de n tours vaut n. Copier rend la ligne du fichier, sans cette note.

## Vues

| Zone | Vues |
| --- | --- |
| Gauche | Fichiers, Symboles |
| Code | Accueil, Source, Désassemblage, Trace, Timing, Retour arrière, Couverture |
| Données | Registres, Watch, Périphériques, Système, RTOS, Threads, Pile, Breakpoints, Faute |
| Bas | Console, Mémoire, Terminal, ITM, Profil, Variables tracées, Temps des tâches, Compteurs |

Chaque zone est un jeu d'onglets ; le menu Vues ouvre n'importe quelle vue dans une fenêtre à part.

- **Fichiers** : les sources du programme par dossier, dépliées sur leurs fonctions ; le fichier où s'est arrêté le PC est en gras. Double-clic : la source s'ouvre.
- **Symboles** (sYmbol.Browse) : les fonctions et variables globales de l'ELF (et des ELF ajoutés), filtrées par nom (sous-chaîne, ou motif avec `*` et `?`), avec adresse, taille, fichier et ligne. Double-clic : la source d'une fonction, la mémoire d'une variable ; clic droit : Ajouter au Watch, Désassembler, Afficher en mémoire, Type (`ptype`, cible arrêtée).
- **Source** et **Désassemblage** suivent le PC. Le désassemblage intercale chaque ligne C avant ses instructions (source mêlée). Un double-clic pose ou retire un breakpoint. Le reste est dans [Vue Source](#vue-source).
- Les autres vues sont décrites dans les pages [Breakpoints](Breakpoints), [Données et périphériques](Données-et-périphériques), [RTOS et threads](RTOS-et-threads) et [Trace](Trace-et-mesures).

## Barre d'état

Elle montre de gauche à droite, les quatre premiers en pastilles de couleur (grises quand elles ne s'appliquent pas) :

- l'état de la cible : ARRÊTÉ, RUNNING, TERMINÉ (programme natif fini) ou DÉCONNECTÉ ;
- le monde du cœur, S (sécurisé) ou NS, sur un cœur TrustZone ([TrustZone](TrustZone-et-multi-cœur)) ;
- la tâche suivie (« Suivie : worker »), quand les vues montrent le contexte d'une tâche du RTOS ([RTOS et threads](RTOS-et-threads)) ;
- le voyant LIVE, allumé quand des vues se rafraîchissent cible en marche ;
- la tâche RTOS courante ;
- le dernier message : raison de l'arrêt, bilan d'un Step.Change, faute en cours (« Faute : BusFault : … »), erreur.

## Fichiers

Les boîtes d'ouverture et d'enregistrement sont celles de GdbTrace, au thème de la fenêtre : chemin modifiable en haut, emplacements et dossiers récents à gauche, liste triable au centre, case pour les fichiers cachés. Dans le champ du nom, un chemin (absolu, relatif ou `~`) mène à son dossier ou choisit le fichier, et un motif (`*.hex`) filtre la liste. À l'enregistrement, l'extension du type choisi s'ajoute à un nom qui n'en a pas, et remplacer un fichier se confirme.

Les autres boîtes de dialogue (options d'un breakpoint, Go.Till, ETM par SWO, confirmations) suivent le thème aussi ; une valeur refusée est expliquée dans la boîte, qui reste ouverte.

## Thème

Le bouton lune / soleil, à droite de la barre d'outils, passe du clair au sombre (aussi Affichage › Sombre). **Affichage › Thème** choisit parmi 15 familles, chacune en clair et en sombre : bootstrap (défaut), nord, one, solarized, gruvbox, catppuccin, tokyo-night… Vues, graphiques et coloration suivent, et les textes restent lisibles sur chaque fond. Le thème est gardé dans le layout.

Les thèmes viennent de `ttkbootstrap`, installé avec GdbTrace. Sans lui, l'interface marche avec les couleurs de base de Tk, sans mode sombre, et le menu Affichage le dit.

## Disposition

- Clic droit sur un onglet : **Détacher** la vue dans une fenêtre flottante, ou la **Déplacer** vers une autre zone.
- **Fichier › Enregistrer le layout** écrit `gdbtrace-layout.json` ; `--layout` en choisit un autre. Il garde la disposition des vues, le thème, les raccourcis changés, les fichiers, configurations et dossiers récents. Les vues apparues depuis la sauvegarde prennent leur place par défaut.
