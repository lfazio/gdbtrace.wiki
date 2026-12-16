GdbTrace a un adaptateur de débogage (Debug Adapter Protocol, DAP) : `python -m gdbtrace.dap`, ou `gdbtrace-dap`, sur stdio. VS Code (extension `vscode/gdbtrace` du dépôt), nvim-dap ou Emacs (dap-mode) pilotent alors une session GdbTrace sans interface — la même que le mode `--batch` et le [serveur MCP](Serveur-MCP) — avec leurs propres vues de débogage. Mêmes cibles et mêmes options : QEMU, OpenOCD, ST-LINK_gdbserver, serveur gdb déjà lancé, programme de l'hôte ; une [configuration de session](Référence-des-options) en YAML convient aussi.

## Installer l'extension VS Code

1. GdbTrace installé dans un Python : `python3 -m venv .venv && .venv/bin/pip install -e '.[etm]'` depuis le dépôt. L'extension prend le `.venv` du dossier de travail, sinon le réglage `gdbtrace.python`, sinon `python3`.
2. L'extension, empaquetée avec Node.js (chez l'utilisateur) :

   ```bash
   cd vscode/gdbtrace
   npx @vscode/vsce package --skip-license   # → gdbtrace-0.1.0.vsix (le dépôt n'a pas de fichier de licence)
   code --install-extension gdbtrace-0.1.0.vsix
   ```

   Pour la modifier : ouvrir `vscode/gdbtrace` dans VS Code, puis F5 (fenêtre « Extension Development Host »).

## launch.json

```json
{
  "version": "0.2.0",
  "configurations": [
    { "type": "gdbtrace", "request": "launch", "name": "Démo sous QEMU",
      "program": "${workspaceFolder}/examples/firmware/demo.elf", "args": ["--etm-sim"] },
    { "type": "gdbtrace", "request": "launch", "name": "Nucleo-F746ZG",
      "config": "${workspaceFolder}/configs/nucleo-f746zg.yaml" },
    { "type": "gdbtrace", "request": "launch", "name": "Programme de l'hôte",
      "program": "${workspaceFolder}/examples/native/pthreads", "args": ["--args", "100"] }
  ]
}
```

| Attribut | Rôle |
| --- | --- |
| `program` | ELF : firmware Cortex-M (QEMU par défaut) ou programme de l'hôte |
| `config` | configuration de session (YAML) |
| `args` | autres options de la ligne de commande (liste, ou texte) : `--openocd`, `--stlink`, `--svd`, `--etm-sim`, `--swo-config`… |
| `cwd` | répertoire de travail (chemins relatifs des options) |
| `stopOnEntry` | rester arrêté après la connexion ; par défaut, Go jusqu'au premier breakpoint |
| `python` | interpréteur de cette configuration (extension VS Code) |

`--batch`, `--script` et `--junit` n'ont pas de sens ici et sont refusés.

## Ce que donne la session

| Dans VS Code | Côté GdbTrace |
| --- | --- |
| Breakpoints de ligne : condition, nombre de passages, message | condition gdb ; arrêt au Nᵉ passage ; message `{expr}` journalisé sans arrêt (breakpoint à message) |
| Breakpoints de fonction, d'instruction (vue Désassemblage) | `-break-insert fonction`, `*adresse` |
| Case « Fautes Cortex-M » (breakpoints d'exception) | arrêt sur faute : vector catch, sinon breakpoints sur les gestionnaires |
| Threads | threads de gdb (pthreads, cœurs d'un même serveur), autres cœurs (`--core`), tâches du RTOS : FreeRTOS, RIOT, ThreadX, Zephyr (pile relue par leur contexte) |
| Pile, Variables | frames de gdb ; locales (structures et tableaux dépliables), registres de la frame, périphériques du SVD (registres décodés, champs) ; pour une frame de tâche, ses locales et ses registres, lus dans son contexte |
| Console de débogage | expression C dans la frame ; `>code` : Python avec l'objet `gdbtrace` (`>gdbtrace.coverage()`, `>gdbtrace.task_times()`) ; `-exec cmd` : commande de gdb |
| Continuer, Pas, Pause | Go, Step.Over, Step, Go.Return ; pas d'instruction (granularité instruction) ; Break |
| Mémoire, Désassemblage | lecture, écriture ; désassemblage avec source et ligne |
| Pas en arrière | retour arrière dans la trace (`gdbtrace.step_back`, `gdbtrace.reverse_continue`) : annoncé seulement s'il existe |

- La sortie du programme (programme de l'hôte), les messages des breakpoints à message et le journal de GdbTrace (programmation, trace) arrivent dans la console de débogage.
- Un breakpoint ajouté cible en marche est posé par un arrêt et une reprise invisibles (gdb, en all-stop, ne pose rien cible en marche) ; si la cible s'est arrêtée d'elle-même entre-temps (breakpoint, faute), cet arrêt est rapporté.
- Les pas tournent dans un fil à part : Pause reste disponible pendant un pas long.
- Une tâche du RTOS qui ne tourne pas se lit comme un thread : pile, locales et registres de chaque frame, expressions de la console évaluées dans la frame choisie. Son contexte est chargé dans le cœur le temps de la lecture, puis les registres réels sont remis ([RTOS et threads](RTOS-et-threads)).
- Un pas sur le fil d'une tâche suspendue la fait reprendre : Go jusqu'à sa reprise (Pas à pas principal, Pas à pas détaillé : dans sa première frame hors du noyau, puis la ligne finie ; Pas à pas sortant : jusqu'au retour dans l'appelante de la frame du haut ; granularité instruction : sa prochaine instruction), puis arrêt dans la tâche, devenue courante. Continuer reprend toute la cible.

## Autres clients DAP

nvim-dap :

```lua
local dap = require("dap")
dap.adapters.gdbtrace = { type = "executable", command = "gdbtrace-dap" }
dap.configurations.c = {
  { type = "gdbtrace", request = "launch", name = "GdbTrace",
    program = "${workspaceFolder}/build/firmware.elf", args = { "--etm-sim" } },
}
```

Emacs (dap-mode) :

```elisp
(dap-register-debug-provider "gdbtrace"
  (lambda (conf) (plist-put conf :dap-server-path '("gdbtrace-dap"))))
(dap-register-debug-template "GdbTrace QEMU"
  (list :type "gdbtrace" :request "launch" :name "GdbTrace"
        :program "build/firmware.elf" :args ["--etm-sim"]))
```

Le protocole : en-têtes `Content-Length`, ligne vide, corps JSON en UTF-8. `initialize`, puis `launch` ; l'adaptateur répond une fois connecté et envoie `initialized` ; le client pose ses breakpoints et envoie `configurationDone`. Événements : `stopped` (raison : breakpoint, function breakpoint, instruction breakpoint, data breakpoint, step, pause, exception, entry), `continued` (reprise non demandée), `output`, `exited`, `terminated`.

## Limites

- Pas de `setDataBreakpoints` : les watchpoints se posent par la console (`>gdbtrace.watch("x")`).
- `attach` est un `launch` (les options disent déjà s'il faut se rattacher : `--remote`, `--pid`, `--no-load`).
- Les tests (`tests/test_dap.py`) pilotent l'adaptateur par un client DAP en Python, sous QEMU et sur un programme de l'hôte ; l'extension elle-même se vérifie par son manifeste et la syntaxe de `extension.js`.
