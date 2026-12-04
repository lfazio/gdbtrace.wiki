Le retour arrière (Step.Back) montre l'état du cœur à n'importe quel point de l'exécution tracée : on recule d'une instruction ou d'une ligne, on revient à l'appelant ou au passage précédent sur un breakpoint, et on lit les registres et les variables à cette position. La cible, elle, ne bouge pas : tout est reconstitué depuis la trace d'instructions.

## Ce qu'il faut

- **Une trace d'instructions** de l'exécution : ETM (par SWO ou par l'ETR), MTB, ou trace simulée sous QEMU (`--etm-sim`, `--mtb-sim`). Voir [Trace ETM](Trace-ETM) et [Trace MTB](Trace-MTB).
- **Unicorn** pour rejouer registres et mémoire : `pip install -e '.[replay]'` (compris dans `.[dev]`). Sans lui, le retour arrière donne la position seulement : instruction, fonction, ligne, pile d'appels.
- **Les instantanés activés** : option `--replay` (clé `trace.replay` d'une configuration), ou `gdbtrace.replay.enable()`. À chaque reprise, la cible arrêtée est relevée : registres (cœur, msp, psp, control, primask, basepri, faultmask), sections inscriptibles de l'ELF (`.data`, `.bss`…) et pile, de `sp` jusqu'au sommet de pile de la table des vecteurs. Le retour arrière porte sur les exécutions qui suivent l'activation.
- Un Cortex-M : le rejeu exécute du Thumb. Sur une cible RISC-V, `--replay` est refusé.

```bash
python -m gdbtrace examples/firmware/demo.elf --etm-sim --replay
```

## Positions

Une position est un **index de Trace.List** : -1 est la dernière instruction tracée avant l'arrêt, -2 celle d'avant… ; 0 (ou `end()`) est l'état réel de la cible arrêtée. L'état à une position est celui **avant** l'exécution de cette instruction.

Depuis l'instantané de la reprise, chaque instruction de la trace est exécutée par Unicorn sur le code de l'ELF ; des points de contrôle réguliers évitent de tout rejouer à chaque déplacement (quelques secondes au plus pour une longue trace).

- **Inconnu, jamais inventé.** Une lecture de périphérique (0x40000000-0x5FFFFFFF, 0xE0000000 et au-delà) ou de mémoire hors instantané rend inconnu ce qu'elle produit, et l'inconnu se propage : registres calculés à partir de lui, octets écrits, drapeaux. Une valeur inconnue s'affiche « ? » (None en script).
- **Exceptions.** Les entrées et retours d'exception de la trace sont faits par GdbTrace (Unicorn n'a pas de NVIC) : cadre empilé (étendu si la FPU est active), EXC_RETURN dans `lr`, mode Handler ; au retour, cadre dépilé.
- **Blocs IT.** Une instruction IT emporte tout son bloc ; une exception prise au milieu du bloc le range, et la suite du bloc n'est pas rejouée deux fois au retour.
- **Désynchronisation.** Si Unicorn allait ailleurs que la trace alors que rien d'inconnu ne décidait du branchement, l'état est faux quelque part : les registres (sauf `sp`) deviennent inconnus et la désynchronisation est comptée (`state()["désynchronisations"]`).

**Pas par ligne.** Seules comptent les positions de même profondeur d'exception que le départ, ou moindre : un gestionnaire pris pendant la ligne est enjambé. Depuis un gestionnaire, on sort vers le code interrompu. Une entrée enchaînée (tail-chaining) remplace l'exception du sommet de la pile.

## Dans l'interface

Vue **Retour arrière** (menu Vues) :
- boutons : breakpoint précédent, ligne et instruction en arrière, en avant, retour à l'appelant, état réel ;
- champ d'index de Trace.List ;
- registres rejoués (« ? » : inconnu), pile d'appels reconstituée, variables globales lues dans la mémoire rejouée.

Un bandeau « RETOUR ARRIÈRE » reste affiché tant que la position n'est pas l'état réel, et la vue Source suit la position. Dans la vue Trace, le bouton **Retour ici** (barre de recherche) va à la ligne choisie.

## En script

```python
r = gdbtrace.replay
gdbtrace.break_("update_sensor")
gdbtrace.go(); gdbtrace.wait(10)      # instantané pris à cette reprise…
gdbtrace.go(); gdbtrace.wait(10)      # …et à celle-ci : sa trace se rejoue
st = r.where()                        # état réel : l'arrêt sur update_sensor
b = r.back(3)                         # trois instructions en arrière
print(b["index"], b["fonction"], hex(b["registres"]["sp"]))
r.back(line=True)                     # une ligne en arrière : dans main, avant l'appel
r.step(line=True)                     # une ligne en avant : de nouveau dans update_sensor
print(r.out()["fonction"])            # l'instruction qui a appelé la fonction courante
print(r.var("counter"))               # variable globale à la position (None : inconnue)
assert r.back_to_break()["pc"] == st["pc"]   # passage précédent sur le breakpoint
r.end()                               # retour à l'état réel
```

| Fonction | Effet |
| --- | --- |
| `replay.enable(on=True)` | instantanés à chaque reprise (comme `--replay`) |
| `replay.where()`, `replay.state()` | position, instruction, fonction, ligne, registres (None : inconnu), pile, désynchronisations ; `réel` : l'état réel |
| `replay.goto(index)` | va à l'index de Trace.List |
| `replay.back(n=1, line=False)`, `replay.step(n=1, line=False)` | `n` instructions (ou lignes) en arrière, en avant |
| `replay.out()`, `replay.finish()` | l'appel de la fonction courante (en arrière) ; sa sortie (en avant) |
| `replay.back_to_break()`, `replay.forward_to_break()` | passage précédent, suivant sur un breakpoint |
| `replay.regs()`, `replay.read(addr, n)`, `replay.var(nom, taille)` | registres, octets, variable globale à la position |
| `replay.end()` | retour à l'état réel |
| `step_back(n=1, line=True)`, `reverse_continue()` | Step.Back et Go arrière, comme dans VS Code |

## Serveur MCP et VS Code

Outils `replay_state` (`enable` : activer les instantanés), `replay_goto` (`index`) et `replay_step` (`back`, `line`, `count`, `out`, `to_break`) : voir [Serveur MCP](Serveur-MCP).

Dans VS Code, le pas en arrière et le Continuer en arrière sont actifs ([VS Code et DAP](VS-Code-et-DAP)). Tant qu'une position de retour est en cours, Pas, Pas à pas détaillé, Pas à pas sortant et Continuer avancent dans la trace jusqu'à l'état réel ; la pile et les registres affichés sont ceux du rejeu.

## Limites

- L'état des périphériques n'est pas rejoué : ce qui en dépend est inconnu (le compteur `timer_seen` de la démo, lu dans TIMER0).
- La mémoire hors des sections de l'ELF et de la pile relevée (tas d'un allocateur dans une zone non décrite, écritures DMA) n'est pas suivie.
- Un trou dans la trace (débordement de l'ETM, octets SWO perdus) rend tous les registres inconnus à partir de lui : ce qui s'est exécuté entre-temps n'est pas connu.
- Cortex-M seulement (Thumb) ; pas de RISC-V.
