GdbTrace débogue aussi un cœur RISC-V 32 bits sous QEMU (machine `virt`) : run-control, registres et CSR, fautes, FreeRTOS, chrono et trace d'instructions simulée. L'architecture est lue dans l'ELF : rien à déclarer. Il n'y a pas encore de carte RISC-V de test : c'est QEMU seulement.

## Installer et lancer

```bash
sudo apt install qemu-system-misc gcc-riscv64-unknown-elf picolibc-riscv64-unknown-elf
make -C examples/riscv                                   # demo.elf (rv32imac), freertos.elf
python -m gdbtrace examples/riscv/demo.elf               # interface, QEMU virt
python -m gdbtrace examples/riscv/demo.elf --etm-sim     # + trace d'instructions simulée
python -m gdbtrace examples/riscv/freertos.elf             # FreeRTOS : vue RTOS, temps des tâches
```

QEMU est lancé en `qemu-system-riscv32 -M virt -bios none` : l'ELF est l'image de démarrage, à 0x80000000 ; le cœur part de la ROM de reset (0x1000), qui saute à l'ELF. Un reset remet `pc` à l'entrée de l'ELF. `--machine` choisit une autre machine QEMU. `python -m gdbtrace.mcp --check` dit si les outils RISC-V sont là.

La démo `examples/riscv` reprend la boucle de la démo Cortex-M (`fib`, `update_sensor`, `delay`, `counter`), avec une interruption de minuterie du CLINT (mode machine) qui compte les `ticks`. Elle provoque une faute à la demande : `fault_kind` écrite après l'arrivée dans `main`, à 1 pour une instruction illégale, 2 pour une opération atomique mal alignée, 3 pour une lecture à une adresse sans mémoire.

## Ce qui marche

| Fonction | RISC-V |
| --- | --- |
| Run-control, breakpoints, watchpoints, Go.Till, Step.Till | comme sur Cortex-M |
| Registres | entiers sous leurs noms de l'ABI (`ra`, `sp`, `a0`…), puis le groupe CSR du mode machine : `mstatus`, `misa`, `mtvec`, `mcause` décodés, `mepc` avec sa fonction, `mie`, `mip`, `mtval`, `mcycle`, `minstret`… |
| Fautes | cause en clair d'après `mcause` (instruction illégale, accès mal aligné, faute d'accès…), instruction fautive (`mepc`) avec sa fonction et sa ligne, `mtval` ; vue Faute, `gdbtrace.fault()`, outil MCP `fault` |
| Arrêt sur faute | breakpoint sur le gestionnaire de traps (`mtvec`), conditionné par `mcause` : une exception, hors `ebreak` et `ecall` ; évalué à chaque trap, interruptions de la minuterie comprises (la cible ralentit) |
| Trace d'instructions | simulée depuis le journal de QEMU (`--etm-sim`) : Trace.List (RV32 et compressé), flot d'appels, couverture, timing, arbre d'appels, distributions ; les traps sont nommés d'après `mcause` (« [minuterie M] ») ; cycles d'un modèle simple (1 par instruction, 2 pour un chargement ou un branchement pris, 3 pour une multiplication, 20 pour une division) |
| Chrono | `mtime` du CLINT (10 MHz sous QEMU : temps simulé), en ticks de mtime |
| FreeRTOS | port GCC/RISC-V : vue RTOS, pile et contexte de chaque tâche (cadre de `portContext.h`) ; temps des tâches par le journal `gdbtrace_task_log` en RAM, horodaté par `mtime` |
| Serveur MCP, DAP, scripts, JUnit | comme sur Cortex-M |

## Ce qui ne s'applique pas

Rien du Cortex-M n'est lu : ni CPUID, ni tables ROM CoreSight, ni ICSR, ni TrustZone, ni MPU. Les options propres au Cortex-M sont refusées à la connexion, en le disant : `--swo-config`, `--etm-config`, `--mtb`, `--mtb-sim`, `--var-trace`, `--replay`, `--stlink`, `--core`, `--device`. Les fonctions de script correspondantes (MPU, SAU, CoreSight, compteurs) le disent aussi (« Cortex-M seulement »). Les vues sans objet (ITM, Variables tracées…) disent pourquoi elles restent vides.

## Limites (QEMU `virt`)

- Pas de trace matérielle : la trace est celle du journal de QEMU.
- Pas de PMP décodée, ni plusieurs harts (`--core` refusé), ni retour arrière (le rejeu exécute du Thumb).
- QEMU émule un chargement mal aligné sans faute : la démo prend une opération atomique, rapportée en cause 4. `mtvec` ignore une adresse non alignée sur 4 octets (bits de mode) : le gestionnaire de la démo est `aligned(4)`. Une lecture sans mémoire (0x80000) est une faute d'accès ; 0x1000 est la ROM de reset.
