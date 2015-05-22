SIMTOI ships with several minimization engines and includes optional support
for a few additional engines. The minimization engines attempt to find the best
set of parameter values given the data and model supplied by the user.

To get a list of all supported minimization engines and their IDs, run the
following command on the console:

    simtoi --list-engines

A minimization engine may be selected from within the GUI by choosing the
appropriate name in the drop-down box. The minimization engine may also be
selected by specifying name of the engine as a [command line option](Command-Line-Options)

### Standard Engine Output

_Most_ (but not all) minimization engines will write files to
the specified output directory (either as specified in the text box in the GUI
or by `-o` on the [command line](Command-Line-Options)). These files are frequently
composed of ASCII representations of the original data, ASCII versions of the
best-fit model simulated data, a [summary file](Minimization-Engine-Summary-File),
and the [best fit parameter file](Minimization-Engine-Best-Fit-File).
_Some_ minimization engines may write additional files to the output directory or
only produce notifications on a console.

### Plotting results

In many cases the SIMTOI developers have written scripts that parse or plot the 
results of the minimization engine output. For example, the results of any minimizer
that generates the aforementioned "standard engine output" may be visualized
using the `plot_data.py` script located in the `simtoi/bin` directory. Other
minimization engines may have different tools. See the documentation below for 
additional details.

## Standard Engines

[Benchmark](Benchmark) - A non-minimizing engine to test SIMTOI's performance

[Gridsearch](Gridsearch) - A N-dimensional, recursive minimization engine for
evaluating a model at regularly spaced intervals throughout an entire parameter space.

[Levmar](Levmar) - A Levenberg-Marquardt optimization algorithm: combining the
steepest descent and the Gauss-Newton optimization methods.

## Bootstrapping Engines

[Bootstrap - Levmar](Bootstrap---Levmar) - A repetitive minimization engine with
dynamic data recalibration to derive realistic uncertainties from model fits.

## Optional Engines

[MultiNest](Multinest) - A Bayesian Nested Sampling Minimizer

[NLOpt](NLOpt) - An open source library providing several engines for non-linear optimization