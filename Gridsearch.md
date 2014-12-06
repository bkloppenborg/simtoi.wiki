The gridsearch minimizer is a N-dimensional, recursive minimization engine for 
evaluating the goodness of fit for a model at regularly spaced intervals 
throughout an entire parameter space. It may be selected from within the GUI
or specified by `gridsearch` on the [command line](Command-Line-Options).
The gridsearch engine will create and periodically write data to the `gridsearch.txt`
file. After the minimization has completed, it will write a 
[summary file](Minimization Engine Summary File) and
[best-fit file](Minimization-Engine-Best-Fit-File) to the output directory
and set the model parameters to the best-fit values automatically.

## Usage

After loading the data and creating a suitable model, the user should
select which parameters should be explored (by checking "Free") and
then specify the minimum, maximum, and step sizes for each free parameter.
All of this may be done in either the GUI or in the [JSON save file](JSON-Save-File).
Once this step has been completed it is advised that the user save the file
and then begin the minimization process.

## The `gridsearch.txt` file

The `gridsearch.txt` file contains information about all of the sample
sites explored during the gridsearch process. The file has the following
format:

    Param0, Param1, ..., ParamN, chi2r

For example:

```
# Param0, Param1, ..., ParamN, chi2r
1.000000e+00, 1.000000e-01, 9.293030e+02
1.000000e+00, 2.000000e-01, 9.762190e+02
...
```

At present SIMTOI does not include any utilities for visualizing this file,
but it is fairly easy to plot in programs such as `gnuplot`.