# Changes in the CO2 extension

## v1.1 (December 2026)

* New `gs_LAI_method` 5 (SWAT+_gs_LAI_part). Nonlinear stomatal factor (MH) in PET and on the crop canopy, LAI ceiling of annual crops, no LAI term in PET.
* New `gs_LAI_method` 6 (SWAT+_gs_crop). Like method 5, but PET has no CO2 effect (rc = 49 s/m at every CO2).
* New `gs_LAI_method` 7 and 8. Methods 3 and 4 with qa = 0.15 in the LAI term of PET (sensitivity test).
* Changed files are `src/et_pot.f90` and `src/pl_leaf_gro.f90` only. Methods 0 to 4 give the same output as in v1.0.
* New example input `co2/examples/co2_input/co2_window_550.cli` (550 ppm from March to October).
* `co2/executables/swatplus_diag.exe` replaced by the v1.1 debug build. The v1.0 release executable `swatplus_rel.exe` is removed because it lacks methods 5 to 8.

## v1.0

* Dynamic CO2 input (`co2.cli`), reference CO2 (`co2_ref`), methods 0 to 4 and crop `q_lai`.
