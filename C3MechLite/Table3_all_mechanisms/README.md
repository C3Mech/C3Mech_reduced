## Compatibility

The primary models use the [linear mixture rule in reduced pressure (LMRR)](https://doi.org/10.1016/j.proci.2016.06.068).
The independent-collider (IC) inputs in `LEGACY/` provide an alternative for solvers without LMRR support.

For Cantera, load `<model>.yaml` if your version supports the `linear-Burke` rate type.
Otherwise, use `LEGACY/<model>_IC.yaml`.
For CHEMKIN, use `<model>.MECH` if your solver supports `LOWMX`, `LOWSP`, `TROEMX`, and `TROESP`.
Otherwise, use `LEGACY/<model>_IC.MECH`. Both CHEMKIN inputs use `<model>.THERM` and `<model>.TRAN`
from the model directory.

## Number of species and reactions contained in each mechanism
### Sub-mechanisms of C3MechLiteV4.2.0 (corresponding to Table 3 in the original V4.0.1 publication and Table 2 in the corrigendum)

| Mechanism                 | Species | LMRR reactions | IC reactions | Redundancy             |
| ------------------------- | ------: | -------------: | -----------: | ---------------------- |
| Table3_H2_11sp            |      11 |             28 |           30 | Same as H2_11sp        |
| Table3_H2-CO_14sp         |      14 |             40 |           42 | Same as H2-CO_14sp     |
| Table3_H2-NOx_19sp        |      19 |             90 |           97 | Same as H2-NOx_19sp    |
| Table3_H2-CO-NOx_22sp     |      22 |            106 |          113 | Same as H2-CO-NOx_22sp |
| Table3_NH3_25sp           |      25 |            164 |          180 | Same as H2-NH3_25sp    |
| Table3_H2-NH3_25sp        |      25 |            164 |          180 | Same as H2-NH3_25sp    |
| Table3_H2-CO-NH3_29sp     |      29 |            194 |          210 | Same as H2-CO-NH3_29sp |
| Table3_H2-CH4_35sp        |      35 |            253 |          256 |                        |
| Table3_CH4_36sp           |      36 |            256 |          259 | Same as H2-CH4_36sp    |
| Table3_NG_45sp            |      45 |            332 |          335 | Same as H2-NG_45sp     |
| Table3_H2-NG_45sp         |      45 |            332 |          335 | Same as H2-NG_45sp     |
| Table3_H2-CH4-NOx_47sp    |      47 |            378 |          391 |                        |
| Table3_H2-CO-CH4-NOx_47sp |      47 |            359 |          372 |                        |
| Table3_H2-CO-NH3-CH4_47sp |      47 |            393 |          406 |                        |
| Table3_H2-NH3-CH4_49sp    |      49 |            423 |          440 |                        |
| Table3_CH4-NOx_49sp       |      49 |            396 |          409 |                        |
| Table3_NH3-CH4_50sp       |      50 |            424 |          441 |                        |
| Table3_H2-NH3-NG_57sp     |      57 |            474 |          487 |                        |
| Table3_H2-CO-NH3-NG_58sp  |      58 |            478 |          491 |                        |
| Table3_NG-NOx_58sp        |      58 |            482 |          495 |                        |
| Table3_H2-NG-NOx_58sp     |      58 |            482 |          495 |                        |
| Table3_H2-CO-NG-NOx_58sp  |      58 |            482 |          495 |                        |
| Table3_NH3-NG_61sp        |      61 |            516 |          533 | Same as C3MechLite     |

The LMRR inputs group collider-specific falloff terms into single reaction records.
The IC counts refer to the inputs in `LEGACY/`.

**Redundancy** indicates if the mechanism is identical to one of the 10 mechanisms proposed in the article.

## Structure of this directory
```text
Table3_all_mechanisms/   # Sub-mechanisms included in Table 3 of (https://doi.org/10.1016/j.combustflame.2025.114410)
├── <model>.MECH         # Main kinetics (LMRR)
├── <model>.THERM        # Thermochemistry
├── <model>.TRAN         # Transport
├── <model>.yaml         # Cantera model (LMRR)
└── LEGACY/
    ├── <model>_IC.MECH  # Kinetics (IC)
    └── <model>_IC.yaml  # Cantera model (IC)
```

