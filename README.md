# Data for Multi-reference diagnostics paper

## CH3CHOO-full-decomposition

Contains the output files from Molpro and PySCF computations for the full unimolecular decomposition of CH<sub>3</sub>CHOO anti-Criegee.

| Sub-folder | Level of theory and basis set | Software | Property studied |
|--------|-------------|-------------------|---|
| mp2 | MP2/aug-cc-pVTZ | Molpro 2024.1 | Energy |
| ccsd | CCSD/aug-cc-pVDZ | Molpro 2024.1 | $T_1$, $D_1$ and $D_2$ |
| caspt2 | CASPT2 ($12e, 10o$)/aug-cc-pVTZ | Molpro 2024.1 | Energy |
| hono-luno | CCSD/aug-cc-pVDZ | PySCF 2.14.0 | HONO and LUNO populations |


