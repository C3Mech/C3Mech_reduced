## Compatibility

The primary models use the [linear mixture rule in reduced pressure (LMRR)](https://doi.org/10.1016/j.proci.2016.06.068).
The independent-collider (IC) inputs in `LEGACY/` provide an alternative for solvers without LMRR support.

For Cantera, load `<model>.yaml` if your version supports the `linear-Burke` rate type.
Otherwise, use `LEGACY/<model>_IC.yaml`.
For CHEMKIN, use `<model>.MECH` if your solver supports `LOWMX`, `LOWSP`, `TROEMX`, and `TROESP`.
Otherwise, use `LEGACY/<model>_IC.MECH`. Both CHEMKIN inputs use `<model>.THERM` and `<model>.TRAN`
from the model directory.

## Structure of this directory
```text
./
├── <model>.MECH             # Main kinetics (LMRR)
├── <model>.THERM            # Thermochemistry
├── <model>.TRAN             # Transport
├── <model>.yaml             # Cantera model (LMRR)
├── LEGACY/
│   ├── <model>_IC.MECH      # Kinetics (IC)
│   └── <model>_IC.yaml      # Cantera model (IC)
│
└── Table3_all_mechanisms/   # Sub-mechanisms included in Table 3 of (https://doi.org/10.1016/j.combustflame.2025.114410)
    ├── <model>.MECH         # Main kinetics (LMRR)
    ├── <model>.THERM        # Thermochemistry
    ├── <model>.TRAN         # Transport
    ├── <model>.yaml         # Cantera model (LMRR)
    └── LEGACY/
        ├── <model>_IC.MECH  # Kinetics (IC)
        └── <model>_IC.yaml  # Cantera model (IC)
```
