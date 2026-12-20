Les option bytes d'un STM32 règlent la puce au démarrage : protection en lecture (RDP), seuil du BOR, chiens de garde, reset à l'entrée en Stop ou en Standby, démarrage, protection en écriture de la flash. GdbTrace les lit en clair et n'en écrit que les champs sûrs.

## Familles

La puce est reconnue par DBGMCU_IDCODE (0x40015800 sur un Cortex-M0/M0+, 0xE0042000 au-delà). Champs et séquences d'après les manuels de référence de ST :

| Famille | Manuel | Registres | Écriture |
| --- | --- | --- | --- |
| STM32F0 | RM0091 | FLASH_OBR, FLASH_WRPR | zone 0x1FFFF800 effacée puis reprogrammée par demi-mots (complément écrit par le matériel), RDP réécrit à 0xAA |
| STM32G0x0 | RM0454 | FLASH_OPTR, WRP1AR/BR | OPTSTRT, puis chargement par OBL_LAUNCH |
| STM32F446 | RM0390 | FLASH_OPTCR | OPTSTRT |
| STM32F74x/F75x | RM0385 | FLASH_OPTCR, OPTCR1 (adresses de démarrage) | OPTSTRT |

La STM32N6 n'a pas d'option bytes (fusibles OTP du BSEC), et QEMU non plus : c'est dit.

## Lire

Onglet **Option bytes** de la vue Système, `gdbtrace.option_bytes()`, outil MCP `option_bytes` (cible arrêtée) : niveau de protection en lecture, BOR, chiens de garde (logiciel ou matériel, gelés ou non en Stop et Standby), `nRST_STOP` / `nRST_STDBY`, démarrage (`nBOOT0`, `nBOOT1`, `BOOT_ADD0/1`…), pages ou secteurs protégés en écriture, octets libres du F0.

```python
ob = gdbtrace.option_bytes()          # décodé, par section
print(ob.summary())                   # STM32F7 (DEV_ID 0x449) : RDP 0xaa, niveau 0 : pas de protection en lecture
print(ob.family, ob.rdp_level)        # STM32F7 0
print(ob.get("BOR_LEV"))
```

## Écrire, sans risque

Seuls les champs **réversibles** s'écrivent : BOR, chiens de garde, `nRST_*`, démarrage, protection en écriture, octets libres du F0. Le reste est refusé, en le disant :

- **jamais RDP** : passer au niveau 1 puis revenir au 0 efface la flash, et le niveau 2 est irréversible ;
- une puce qui n'est pas au niveau 0 refuse toute écriture ;
- ni le mode PCROP du F4 (`SPRMOD`), ni la double banque du G0 (`DUAL_BANK`, `nSWAP_BANK`).

```python
gdbtrace.option_bytes_set(confirm=True, BOR_LEV=1)          # chargés, relus, comparés
gdbtrace.option_bytes_set(confirm=True, launch=False, nWRP=0xFF)
```

`confirm=True` est requis. Les valeurs sont programmées, puis chargées par la puce (OBL_LAUNCH, ou reset : la cible repart arrêtée), relues et comparées à celles demandées. `launch=False` : programmées seulement, chargées au prochain reset. Dans l'onglet, un double-clic sur un champ sûr le modifie, après confirmation. Outil MCP `option_bytes_set` (`fields` : `{"BOR_LEV": 1}`, `confirm`), annoté destructif.

## Sur les cartes

Le test sur carte (`boards.option_bytes_passes`) lit et décode les option bytes de la F072, de la G070, de la F446 et de la F746, et vérifie le niveau 0. Avec `GDBTRACE_OB_WRITE=1`, il écrit en plus un champ inoffensif (l'octet libre `DATA0` du F0, sinon `nRST_STDBY` : les firmwares de test n'entrent jamais en Standby), vérifie la valeur rechargée, puis remet l'ancienne, même si l'écriture ou la relecture échoue. Passé sur la F446 et la F746 (`nRST_STDBY` : 1 → 0 → 1), et sur la F072 (`DATA0` : 0xFF → 0xA5 → 0xFF). Après OBL_LAUNCH, la puce a redémarré sous la sonde et OpenOCD refuse le premier reset : GdbTrace le refait.
