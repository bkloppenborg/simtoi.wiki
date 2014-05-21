SIMTOI has only minimal support for command-line programming.  At present one can setup one minimization process to be executed from the command line.  If multiple minimization runs are desired, shell scripting will be required.

## Requirements
As SIMTOI uses OpenGL to render models, the shell from which SIMTOI is executed must:
* Have access to a (local) window manager
* Use a window manager with OpenGL / OpenCL support

## Command line arguments
* -d: string, OIFITS data file(s).  Multiple `-d` will result in sequential loading of files.
* -m: string, SIMTOI JSON model file.
* -e: string, Minimization Engine ID (see CMinimizer subclasses in src/minimizers)
* -w: int, Model area width in pixels
* -s: float, Model area scale
* -c: (none), Close SIMTOI after minimization is complete.
* -display x:y : Run SIMTOI on display 'y' of the computer named 'x'

## Example

```
simtoi -d data_0 [-d data_1 ... -d data_n] -m model.json -e levmar -s scale -w width
```
