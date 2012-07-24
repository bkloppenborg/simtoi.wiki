SIMTOI has only minimal support for command-line programming.

## Requirements
In order to run SIMTOI, the command line from which SIMTOI is executed must:
* Be executed from a terminal with window manager support
* Be on a window manager with OpenGL support (i.e. X11 / Windows / MacOS)

## Command line arguments
* -d: string, OIFITS data file(s).  Multiple `-d` will result in sequential loading of files.
* -m: string, SIMTOI JSON model file.
* -e: string, Minimizer name (any valid enumeration found in CMinimizer::MinimizerTypes)
* -w: int, Model area width in pixels
* -s: float, Model area scale

## Example

```
simtoi -d data_0 [-d data_1 ... -d data_n] -m model.json -e minimizer_name -s scale -w width
```
