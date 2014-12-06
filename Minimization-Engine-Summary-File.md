The "summary file" is a standard output of _most_ of SIMTOI's minimzation engines.
It will be written to the SIMTOI output directory to a file called `summary.txt`.
Each line in this file contains the data file, type of data, and reduced chi2 for 
the data file in CSV format. Each row is guaranteed to have at least the following
information: 

```
filename, file_type, reduced_chi_squared, number_of_data
```

Specific data formats may write additional data to this file as documented below.
This data format is far from ideal and may change in future revisions of SIMTOI.

### OIFITS data

Each row of OIFITS data will have the following content with `n_X...` meaning "number of X"

```
filename, file_type, reduced_chi_squared, number_of_data, vis_amp_chi2r, n_vis_amp, vis_phase_chi2r, n_vis_phase, v2_chi2r, n_v2, t3amp_chi2r, n_t3amp, t3phase_chi2r, n_t3phase
```

### Photometric data

Photometric data conforms to the minimum specifications mentioned above.