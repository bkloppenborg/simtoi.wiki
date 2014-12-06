The benchmark minimizer is a utility to test the performance of SIMTOI.
Like all other minimization engines, it may be used by selecting `benchmark`
from the drop-down menu in the GUI or by specifying `benchmark` as the engine
on the [command line](Command-Line-Options).
The benchmark engine **does not** produce any of the 
[standard output files](Minimization-Engines#standard-engine-output)
Instead all performance metrics are shown in the command line.

The performance is dependent on several factors including hardware capabilities,
the algorithms implemented in the underlying libraries, and some system-specific
configuration options.

***NOTE*** If you find that the benchmark engine is reporting your throughput around
or slightly below 30, 60, 120, or 240 iterations / second, check that your video 
card is NOT forced to sync to your monitor's refresh rate.
You can find this option in the configuration software for your video card (e.g.
`amdcce` or `nvidia-settings`). It may be identified as "Sync to VBlank" or "Sync
to refresh rate".

## Sample output

Below is an example of running the benchmark engine on the limb darkening sample
would look like. The GPU used in this test was a NVIDIA GeForce GT 650m (a mobile/laptop
GPU capable of ~650 GFLOP peak performance).

```
./simtoi -m ../samples/LDD-2_0mas-0_5alpha.json -d ../samples/LDD-2_0mas-0_5alpha_v2only.oifits -e benchmark
Data set information for: 
 /home/bkloppenborg/workspace/simtoi/bin/../samples/LDD-2_0mas-0_5alpha_v2only.oifits
N Vis: 0
N V2 : 2310
N T3 : 0
N UV : 2311
Average JD: 2456271.69829
Iteration 0 Chi2r: 35.718611
Iteration 100 Chi2r: 35.589923
Iteration 200 Chi2r: 35.427095
Iteration 300 Chi2r: 35.330246
Iteration 400 Chi2r: 35.451755
Iteration 500 Chi2r: 35.464707
Iteration 600 Chi2r: 35.459391
Iteration 700 Chi2r: 35.463517
Iteration 800 Chi2r: 35.474119
Iteration 900 Chi2r: 35.583909
Benchmark Test completed!
Completed 1000 iterations in 4.78700 seconds.
Throughput: 208.89910 iterations/second.
```

There may be slight variations in the output of the reduced chi-squared due to
floating point precision issues in the summation kernels.