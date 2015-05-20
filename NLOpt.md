[NLOpt](http://ab-initio.mit.edu/wiki/index.php/NLopt) is an Open Source
library which contains several non-linear optimization engines.
NLOpt is not distrbuted with SIMTOI, but is available on many operating
systems as a system library. NLOpt may be enabled following the
instructions below.

In addition to the 
[standard output files](Minimization-Engines#standard-engine-output)
NLOpt will generate some information about fits on the console, thus
it is useful to run SIMTOI from a command line if using NLOpt.


## Licensing and Acknowledgement

If you use an NLOpt minimization engine in your work, please follow
NLOpt's citation suggestions which suggest you cite both the
[algorithim used](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms)
and the entire [NLOpt package](http://ab-initio.mit.edu/wiki/index.php/Citing_NLopt)

## Installing

On many Linux distributions you can find the NLOpt package in your operating
system's package manager. For example, on Ubuntu it can be installed using
the following command:

```
sudo apt-get install libnlopt-dev libnlopt0
```

After this you simply need to recompile SIMTOI to enable the engine:

```
# cmake ..
...
-- NLopt found
--  SIMTOI will include the NLopt minimizers.
```