# Description
The mechanism files placed in the "Source" directory are the ones used to generate Cantera-compatible mechanism files (.yaml).

Chemkin mechanisms allow setting individual parameters for specific third bodies using the keywords LOWMX/TROEMX and LOWSP/TROESP, which are used for the reaction H+O2(+M)=HO2(+M). However, since Cantera does not support these keywords, attempting to compile the mechanisms in the Chemkin folder for Cantera will result in errors.

To avoid this, the mechanism files in this folder define the following reactions differently for Cantera compilation.
H+O2(+M)<=>HO2(+M)
CH3+H(+M)<=>CH4(+M)
H+NH2(+M)<=>NH3(+M)
2NH2(+M)<=>N2H4(+M)
H+NO(+M)<=>HNO(+M)
Due to this, reaction counts differ between CHEMKIN-Pro and Cantera-compatible mechanisms. Reported
reaction counts in this repository use the Cantera-compatible mechanism as reference.
