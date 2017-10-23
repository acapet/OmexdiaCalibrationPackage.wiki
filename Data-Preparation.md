# Instruction for formatting your own data in order to use the tool box

In order to be understood by the tool box your data should be organized in one .xlsx file, using your favorite prefix instead of '***' (Example file is given in the repository using the prefix "HAM"). The .xlsx file should contain four sheets named and organized as the following.

### Profiles

This sheet contains profiles for sliced cores, both solid and solute phases.
It should contain at least the following column.

Station | Campaign | Top | Bottom | 'VAR1' | 'VAR1'_ERR | 'VAR2' |  'VAR2'_ERR...
--------|----------|-----|--------|-----------|--------------|-----------|--

Top and Bottom are each slice upper and lower depth (cm, positive below the interface).
It is considered that `VAR1` is an average value between `Top` and `Bottom`.

Any additional column is understood as a profile variable.
If this variable does not directly coincide (in name, definition and units) to a model variable, then the user should add a model diagnostic function to the ***_DIAGS.R files, where correspondong diagnostics should be defined in terms of model variables (see examples).

_TODO : enable the provision of profile data using different vertical grid (for instance stemming from rhizomes for soutes and sliced cores for the solid phase) _

### FLUXES

This sheet is intended for sediment-water interface fluxes. 

Station | Campaign | F'VAR1' | F'VAR1'_ERR | ...
--------|-----------|---------|-------------|----

`VAR1` should correspond to model variables or have a have an equivalent diagnostic function defined.
Basically it is considered that those fluxes are obtained from incubation chambers, ie. they combine diffusive and bio-irrigation fluxes.


### Stations

Station | Campaign |Date | Lon | Lat | ...
--------|-----------|-----|---|-----|-----

In addition it can includes parameters values that are specific for each station : eg. upper porosity, accumulation rate, bottom water concentration (given as `bw_VAR1`), ...

### Microprofiles

Intened for microprofiling data.. not used yed.

Station | Date | Lon | Lat | ...
--------|------|-----|-----|-----