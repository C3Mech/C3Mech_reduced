# C3MechLite and C3MechCore

[**C3MechLiteV4.2.0-rc.3 and C3MechCoreV4.2.0-rc.3**][reduced-release]
are derived from [**C3MechV4.2.0-rc.3**][detailed-release].

[reduced-release]: https://github.com/C3Mech/C3Mech_reduced/releases/tag/V4.2.0-rc.3
[detailed-release]: https://github.com/C3Mech/C3Mech/releases/tag/V4.2.0-rc.3

<img src="assets/c3-logo.png" alt="Computational Chemistry Consortium (C3)" width="220">

**C3MechLiteV4.2.0 and C3MechCoreV4.2.0** are two reduced reaction mechanisms targeting C0–C3 chemical species, including NH3.

See the [Lite inputs](C3MechLite/README.md) and [Core inputs](C3MechCore/README.md) for solver requirements.

This repository is linked to the following publications:
1) Murakami, Y., Wang, Q. D., Liu, S., Zhu, Y., Wang, P., Pratali Maffei, L., Langer, R., Faravelli, T., Pitsch, H., Klippenstein, S. J., Bergthorson, J., Bourque, G., Wagnon, S. W., Senecal, P. K., & Curran, H. J. (2025). C3MechLite: An integrated component library of compact kinetic mechanisms for low-carbon, carbon neutral and zero-carbon fuels, [Combustion and Flame, 282, 114410.](https://doi.org/10.1016/j.combustflame.2025.114410)
2) Murakami, Y., Wang, Q. D., Liu, S., Zhu, Y., Wang, P., Pratali Maffei, L., Langer, R., Faravelli, T., Pitsch, H., Klippenstein, S. J., Bergthorson, J., Bourque, G., Wagnon, S. W., Senecal, P. K., & Curran, H. J. (2026). Corrigendum to "C3MechLite: An integrated component library of compact kinetic mechanisms for low-carbon, carbon neutral and zero-carbon fuels" [Combustion and Flame 282 (2025) 114410], [Combustion and Flame, 114912.](https://doi.org/10.1016/j.combustflame.2026.114912)
3) Girhe, S., Langer, R., Loffredo, F., Pitsch, H., Ammonia combustion kinetic model optimization using elementary rate coefficient and global combustion data, Combustion and Flame, in review, [preprint doi:10.26434/chemrxiv.15011965/v1](https://doi.org/10.26434/chemrxiv.15011965/v1).

## Number of species and reactions contained in each mechanism

| Mechanism              | Species | LMRR reactions | IC reactions | Fuel                                  |
| ---------------------- | ------: | -------------: | -----------: | ------------------------------------- |
| C3MechCoreV4.2.0       |     118 |           1003 |         1020 | C3MechLite + C2H6-C2H5OH-CH3OCH3-C3H8 |
| C3MechLiteV4.2.0       |      61 |            516 |          533 | H2-CO-NH3-CH4-NG-NOx                  |
| H2_11sp                |      11 |             28 |           30 | H2                                    |
| H2-CO_14sp             |      14 |             40 |           42 | H2-CO                                 |
| H2-NOx_19sp            |      19 |             90 |           97 | H2-NOx                                |
| H2-CO-NOx_22sp         |      22 |            106 |          113 | H2-CO-NOx                             |
| H2-NH3_25sp            |      25 |            164 |          180 | H2-NH3                                |
| H2-CO-NH3_29sp         |      29 |            194 |          210 | H2-CO-NH3                             |
| H2-CH4_36sp            |      36 |            256 |          259 | CH4, H2-CH4                           |
| H2-NG_45sp             |      45 |            332 |          335 | NG, H2-NG                             |
| H2-CO-NH3-CH4-NOx_53sp |      53 |            442 |          459 | H2-CO-NH3-CH4-NOx                     |

