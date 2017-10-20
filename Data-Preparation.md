# Instruction for formatting your own data in order to use the tool box

In order to be understood by the tool box your data should be organized in four .xls file, using your favorite prefix instead of '***' (Examples files are given in the repository using the prefix "HAM") 

### ***_PROFILES.xls

This file contains profiles for sliced cores, both solid and solute phases.
It should contain at least the following column.

Station | Campaign | UpperDepth | LowerDepth | VARIABLE1 | VARIABLE1_ERR | VARIABLE2 |  VARIABLE2_ERR...
--------|----------|------------|------------|-----------|--------------|-----------|--

It is considered that `VARIABLE` is an average value between `UpperDepth` and `LowerDepth`.
Any additional column is understood as a profile variable.
If this variable does not directly coincide (in name, definition and units) to a model variable, then the user should add a model diagnostic function to the ***_DIAGS.R files, where correspondong diagnostics should be defined in terms of model variables (see examples).

_TODO : enable the provision of profile data using different vertical grid (for instance stemming from rhizomes for soutes and sliced cores for the solid phase) _

### ***_FLUXES.xls

This file is intended for sediment-water interface fluxes. 

Station | Campaign | 'VAR1' | 'VAR1'_ERR | ...
--------|----------|----|----|----

### ***_STATION.xls

Station | Date | Lon | Lat | ...
--------|------|-----|-----|-----

### ***_MICRO.xls

Station | Date | Lon | Lat | ...
--------|------|-----|-----|-----