Un test de firmware tourne sans interface : `--batch` exécute un script Python (l'objet `gdbtrace`, [Scripting Python](Scripting)) et rend un code de retour. Avec `--junit FICHIER.xml`, ses fonctions `test_*` deviennent les cas d'un rapport JUnit, que les outils d'intégration continue (GitHub Actions, GitLab CI, Jenkins) affichent cas par cas.

## Rapport JUnit

```bash
python -m gdbtrace fw.elf --program --batch --script tests_capteurs.py --junit rapport.xml
```

1. Le script s'exécute d'abord : mise en place (breakpoints, Go jusqu'au bon état…).
2. Puis chacune de ses fonctions `test_*`, dans l'ordre où il les définit, est un cas :
   - **réussi** ;
   - **en échec** : une assertion fausse (`assert`, `AssertionError`) ;
   - **en erreur** : toute autre exception (variable inconnue de gdb, cible qui ne s'arrête pas…).
3. `gdbtrace.check(nom, condition, message)` ajoute un cas en ligne, n'importe où dans le script, et rend la condition.
4. Chaque cas garde sa durée et sa sortie (stdout et stderr, recopiés aussi dans le journal du job).
5. Un script qui ne se charge pas (exception au premier niveau) est un cas en erreur, et ses tests ne tournent pas.

Le code de retour est 1 si un cas est en échec ou en erreur, 0 sinon ; un `check` en échec rend aussi 1 sans `--junit`.

```python
# tests_capteurs.py
gdbtrace.break_("update_sensor", condition="tick == 5", temporary=True)
gdbtrace.go()
gdbtrace.wait(5)
gdbtrace.out()                                  # update_sensor exécutée jusqu'au retour


def test_valeur_du_capteur():
    assert int(gdbtrace.eval("sensors[1].value", "dec")) == 5, "fib(5) attendu"


def test_statut():
    gdbtrace.check("statut", int(gdbtrace.eval("sensors[1].status", "dec")) == 5)


def test_pas_de_faute():
    assert not gdbtrace.fault(quiet=True)["en_faute"]
```

Dans une configuration de session, `script` devient une section :

```yaml
script:
  fichier: tests_capteurs.py
  junit: rapport/junit.xml
```

## Un job sous QEMU

Sans carte, le firmware tourne sous QEMU (Cortex-M3 `mps2-an385` par défaut, M0 `microbit`, M7 `mps2-an500`, M55 `mps3-an547`), trace d'instructions simulée comprise (`--etm-sim`). GitHub Actions :

```yaml
jobs:
  firmware:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get install -y gdb-multiarch qemu-system-arm gcc-arm-none-eabi
      - run: python3 -m venv .venv && .venv/bin/pip install -e '.[etm]'
      - run: make -C firmware
      - run: >
          .venv/bin/python -m gdbtrace firmware/fw.elf --etm-sim --batch
          --script tests/tests_capteurs.py --junit rapport/junit.xml --coverage rapport/couverture.info
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: rapports, path: rapport/ }
```

`--coverage` écrit la couverture de code mesurée par la trace (LCOV `.info`, HTML, JSON), à côté du rapport. Sur une carte, le job tourne sur une machine qui a la sonde (runner auto-hébergé) : mêmes commandes avec `--openocd`, `--stlink` ou `--config configs/<carte>.yaml`.

## Longues captures

Un test long peut enregistrer sa trace sur disque (`--trace-record FICHIER`, voir [Trace et mesures](Trace-et-mesures)) : le fichier se relit ensuite hors du job, couverture et timing de toute la capture calculés à la relecture.
