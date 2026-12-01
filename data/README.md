# Dataset access

The 70 original ANSYS Excel exports were not supplied with the notebook. Obtain `Final simulation.zip` or the original spreadsheets from the project author/course submission files. No public data URL was provided. Do not use the rounded design register as a substitute for raw curves.

Place the files directly in this `data/` folder, or place `Final simulation.zip` in the repository root. Required filenames (case-sensitive): `S1f.xlsx`, `S2f.xlsx`, and `Sf3.xlsx` through `Sf70.xlsx`. The loader reads the first worksheet and maps headers to `L_um`, `t_um`, `b_um`, `h_um`, `V_volt`, `d_um`, `f_uN`. Geometry and displacement are in micrometres, voltage in volts, force in micronewtons. Supply the original two-beam force exports: the notebook divides force by two itself. The saved run reports 5,250 rows (75 per design). Colab also supports uploading the ZIP when prompted.

Only share source data if authorized. No raw data has been fabricated or reconstructed from plots.
