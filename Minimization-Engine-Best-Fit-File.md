The "best-fit parameter file" is a standard output of _most_ of SIMTOI's 
minimzation engines.
It will be written to the SIMTOI output directory to a file called `best_fit.txt`.
In addition to comment lines describing the file (starting with a `#`) there will
be two rows in the file. The first row will contain comma-separated values of
the parameter names. The second row will contain the best-fit values as determined
by the minimization engine. This file will not contain statistical uncertainties
as not all minimization engines estimate these quantities.

### Sample best-fit file

```
# Parameter names in a column.
# Param0, ..., ParamN
Cylinder.Diameter, Cylinder.Height, Orbit.Inc, Orbit.Alpha
9.7235838, 0.53574142, 88.370973, 21.788118
```