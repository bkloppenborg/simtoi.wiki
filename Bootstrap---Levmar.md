Bootstrap-Levmar is a wrapper around the [Levmar](Levmar) minimization engine
that performs multiple minimizations on dynamically re-calibrated, new
realizations of the original observational data. This bootstrapping technique
is one method to derive more realistic uncertainties estimates.

Because Bootstrap-Levmar simply wraps the Levmar minimization engine, it will
perform similarly to Levmar: it will quickly converge upon a local solution.
Thus if you use Bootstrap-Levmar, it is suggested you establish good
upper-lower bounds and provide the best-fit values as determined from some
other minimization engine as a starting point for minimization.

## Output

The Bootstrap-Levmar program produces the 
[standard engine output](Minimization-Engines#standard-engine-output);
however, the resulting data will correspond to the best-fit values provided
at the start of the minimization process. This **may not be the best-fit
value from the bootstrapping process**. It is the responsibility of the 
user to inspect the contents of the `bootstrap_levmar.txt` file to
determine where the best-fit solution resides. After this is complete,
the user may re-export the results using SIMTOI's `File -> Export` function.

### The `bootstrap_levmar.txt` file

This file contains the best-fit result of every minimization conducted
during the bootstrapping process. Each row in the file follows the same
format:

    parameter0, ... , parameterN, reduced_chi_squared

**NOTE** The first row in the file is special. It contains a minimization
to the original data starting from the user-supplied initialization points.
This row is used to set the position of the nominal value in the 
`plot_bootstrap.py` script. If the nominal position is not at the correct
position, you can find a better nominal value using the `plot_histogram.py`
script and update the file.

## Functionality, use, and warnings (i.e. read this)

There are many ways to perform a bootstrap. We have elected to implement a
random sampling process with replacement and dynamic recalibration which
preserves the size of and correlations that exist within the original data set.

By default the Bootstrap-Levmar executes 10,000 Levmar instances with
each instance having a new realization of the observed data. Each minimization
starts from the best-fit values as specified by the parameter value in
the GUI or JSON save file. 

The results of each minimization are saved to the `boostrap_levmar.txt` file 
as discussed above. After the minimization is complete, the user must 
inspect the contents of `bootstrap_levmar.txt` to derive nominal values
and statistical uncertainties. The `plot_histogram.py` and `plot_bootstrap.py`
scripts may be particularly useful for this process.

### Random sampling with replacement

At each bootstrap instance

### Dynamic re-calibration