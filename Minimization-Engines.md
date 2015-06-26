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

The following minimization engines are built-in to SIMTOI and require no
external libraries

| Engine ID                | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| [benchmark](Benchmark)   | Check the performance of SIMTOI on a given data set         |
| [gridsearch](Gridsearch) | An N-dimensional, recursive gridsearch at regularly spaced intervals |
| [levmar](Levmar)         | A Levenberg-Marquardt optimization algorithim               |

## Bootstrapping engines

These engines perform bootstrap sampling by creating new relizations of the data
and running a minimization engine on this new, synthetic data set. Be sure to
read the documentation carefully prior to using these engines.

| Engine ID                | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| [bootstrap_levmar](bootstrap-levmar) | A bootstrapping engine which uses Levmar               |

## Optional Engines

The following minimization engines are *optionally* supported in SIMTOI if they
are found on the system at compile time. See the documentation for each engine
to determine their requirements.

| Engine ID                | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| [multinest](Multinest) | Multinest (Nested Sampling) - global                          |

There are also several engines from the NLOpt library. See our [NLOpt](NLOpt) page for
more information about the following engines:

| Engine ID                | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| nlopt_amoeba             | Amoeba (Nelder-Mead Simplex) - local                        |
| nlopt_bobyqa             | Powell's BOBYQA - local                                     |
| nlopt_cobyla             | Constrained Optimization BY Linear Approximations - local   |
| nlopt_crs2               | Controlled Random Search - global                           |
| nlopt_direct             | DIviding RECTangles Local - global/local                    |
| nlopt_directl            | DIviding RECTangles - global                                |
| nlopt_esch               | ESCH evolutionary algorithm - global                        |
| nlopt_isres              | Improved Stochastic Ranking Evolution Strategy - global     |
| nlopt_mlsl_lds           | Multi-Level Single-Linkage + Amoeba - global/local          |
| nlopt_newuoa             | Powell's NEWUOA - local                                     |
| nlopt_praxis             | PRincipal AXIS - local                                      |
| nlopt_sbplx              | Subplex algorithm - local                                   |