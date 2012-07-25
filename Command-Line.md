SIMTOI has only minimal support for command-line programming.  At present one can setup one minimization process to be executed from the command line.  If multiple minimization runs are desired, shell scripting will be required.

## Requirements
As SIMTOI uses OpenGL to render models, the shell from which SIMTOI is executed must:
* Have access to a (local) window manager
* Use a window manager with OpenGL / OpenCL support

## Command line arguments
* -d: string, OIFITS data file(s).  Multiple `-d` will result in sequential loading of files.
* -m: string, SIMTOI JSON model file.
* -e: int, Minimizer ID (see CMinimizer::MinimizerTypes)
* -w: int, Model area width in pixels
* -s: float, Model area scale
* -c: (none), Close SIMTOI after minimization is complete.

## Example

```
simtoi -d data_0 [-d data_1 ... -d data_n] -m model.json -e minimizer_id -s scale -w width
```
