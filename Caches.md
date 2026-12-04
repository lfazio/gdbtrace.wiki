Les Cortex-M7, M55 et M85 ont des caches L1 d'instructions et de données. GdbTrace les décrit (CACHE.view), les entretient à la demande et, surtout, garde cohérent ce que la sonde lit : sans cela, une variable en cache s'afficherait périmée. Le cœur est reconnu par CPUID : les registres de cache ne sont jamais lus ailleurs (sur un ARMv6-M, c'est une zone réservée).

## Géométrie et état

Onglet **Caches** de la vue Système, `gdbtrace.caches()`, outil MCP `caches` (cible arrêtée) :

- caches présents (CLIDR) et type (CTR) ;
- pour chaque cache, I puis D, choisi par CSSELR puis lu dans CCSIDR : taille, voies, sets, taille de ligne, politiques (WT, WB, RA, WA) ;
- actifs ou non (CCR : IC, DC).

CSSELR est rendu ensuite. Son écriture est sondée comme celle de MPU_RNR : un serveur gdb qui l'ignore est dit.

| Puce | Cœur | I-cache | D-cache | Ligne |
| --- | --- | --- | --- | --- |
| STM32F746 | Cortex-M7 | 4 Ko | 4 Ko | 32 octets |
| STM32N657 | Cortex-M55 | 32 Ko | 32 Ko | 32 octets |

QEMU n'émule pas les caches (CLIDR lu à 0 sur `mps2-an500` et `mps3-an547`) : c'est dit, et rien n'est écrit.

## Cohérence de la sonde

Avec un D-cache actif en écriture différée (write-back), une ligne sale n'est pas encore en mémoire. Mesuré sur les cartes de test :

- **Lectures** : la sonde voit le D-cache. Sur le Cortex-M7 de la F746 (OpenOCD) comme sur le Cortex-M55 de la N6 (ST-LINK_gdbserver), une ligne sale se lit avec la valeur du cœur. Une ligne jetée sans nettoyage laisse voir une autre valeur, restée en RAM.
- **Écritures** : une écriture du débogueur (variable, mémoire, `set var` de gdb) arrive en mémoire et survit à la reprise.
- **I-cache** : il n'est pas cohérent avec les écritures. Un breakpoint logiciel, ou du code chargé en RAM, demande qu'il soit invalidé.

GdbTrace entretient les caches à chaque transition :

1. **À chaque arrêt visible**, le D-cache est nettoyé avant que les vues ne lisent (lignes sales écrites en mémoire). C'est une précaution pour une puce ou un serveur dont la sonde lirait la RAM seule ; sur les deux cartes, la lecture était déjà juste.
2. **Avant une écriture du débogueur** par GdbTrace, les lignes visées sont nettoyées et invalidées.
3. **À la reprise**, les lignes écrites par gdb lui-même (breakpoints logiciels, `load`, `set var`) sont invalidées, ainsi que l'I-cache : du code modifié est relu.

Les écritures de maintenance passent groupées par le port TCL d'OpenOCD. Sans lui (ST-LINK_gdbserver, autre serveur gdb), au-delà de 512 opérations, le nettoyage à l'arrêt est sauté, et c'est dit. Les 32 Ko du M55 de la N6 en demandent 1024 : il n'est pas nettoyé à l'arrêt, et la lecture reste juste.

**`--no-dcache-clean`** (clé `cible.nettoyer-cache: false`, case de la boîte de configuration) : pas de nettoyage à l'arrêt, d'où des arrêts plus rapides.

**En marche**, les lectures en direct (Watch, Périphériques, SNOOPer, RTT) passent par le même port de la sonde. Leur cohérence avec le D-cache n'a été mesurée qu'à l'arrêt : les firmwares de test gardent en écriture immédiate ce qui se lit en marche.

## Maintenance

Cible arrêtée, par l'onglet Caches, le script ou l'outil MCP `cache_maintenance` :

| Opération | Effet | Risque |
| --- | --- | --- |
| `cache_clean()` | D-cache nettoyé : lignes sales écrites en mémoire | aucun |
| `cache_clean(invalidate=True)` | nettoyé puis invalidé | aucun |
| `cache_invalidate("I")` | I-cache invalidé | aucun |
| `cache_invalidate("D", confirm=True)` | D-cache invalidé **sans** nettoyage | les lignes sales sont perdues : `confirm` requis |

Tout le cache (par set et voie : DCCSW, DCCISW, DCISW ; ICIALLU), ou les lignes de `[addr, addr+size)` (par adresse : DCCMVAC, DCCIMVAC, DCIMVAC). `cache_clean` rend le nombre d'opérations.

## Lignes du cache (Cortex-M55)

Le M55 donne au débogueur un accès direct aux RAM de ses caches (registres DCADCLR/DCADCRR, DCAICLR/DCAICRR, TRM r0p2 §4.11). `gdbtrace.cache_lines("D")`, outil `caches` avec `lines` : les lignes valides, leur adresse, propres ou sales ; avec `addr`, la ligne de cette adresse et ses données. Le M7 n'a pas cet accès.

```python
st = gdbtrace.caches()                   # géométrie, actifs
gdbtrace.cache_clean()                   # tout le D-cache
gdbtrace.cache_clean(addr="cache_probe", size=32)
for ln in gdbtrace.cache_lines("D", addr="cache_probe", data=True):   # M55
    print(ln.set, ln.way, hex(ln.address), "sale" if ln.dirty else "propre", ln.data[:2])
```

## Sur les cartes

Les firmwares de test de la Nucleo-F746ZG et de la Nucleo-N657X0-Q activent les deux caches au démarrage (`examples/common/gdbtrace_cache.c`). Leurs données restent hors cache (DTCM sur la F746 ; RAM en écriture immédiate par la MPU sur la N6), sauf `cache_probe` : une ligne de 32 octets en écriture différée (SRAM1 sur la F746, AXISRAM1 sur la N6), réécrite à chaque tick. Le test sur carte (`boards.cache_passes`) s'arrête sans nettoyer et lit la ligne par la sonde (sur le M55, aussi son étiquette, sale, et ses données lues dans le cache). Il nettoie, puis relit : la sonde lit la valeur du cœur avant comme après le nettoyage.

Un cœur rapide produit plus de trace. Caches actifs, la démo FreeRTOS de la N6 fait écrire ~660 Ko/s à l'ETR, contre ~170 Ko/s sans eux. C'est plus que ce que le relais ST-LINK lit en marche (~570 Ko/s) : la lecture en continu a alors des trous, dits par l'état de la trace ([Trace ETM](Trace-ETM)).
