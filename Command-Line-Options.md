In order to ease the process of exploring various models or performing
bootstraps to derive uncertainties, SIMTOI supports a few command
line options. For a current list of command line options run
`simtoi -h` from your shell.

## Requirements

Because SIMTOI uses OpenGL to render models, the shell from which SIMTOI
is executed must:

* Have access to a (local) window manager
* Use a window manager with OpenGL / OpenCL support

## Options

```
Command line usage: simtoi [...]

Options:
  -h, --help       : Show this help message and exit
  -c               : Close SIMTOI after minimization completes [default: off]
  -d               : Input data file. Specify multiple -d to include 
                     many data files.
  -e               : Minimization engine ID (see Wiki)
  -m               : Model input file
  -o               : Output directory
  --list-engines   : Lists all registered minimization engines
  --list-models    : Lists all registered models
  --list-features  : Lists all registered features
  --list-positions : Lists all registered position options

SIMTOI also supports QT commands. For instance you can run SIMTOI from a: 
remotely executed script (or from gnu screen) by adding: 
  -display x:y : Run SIMTOI on display 'y' of the computer named 'x'
In all cases, SIMTOI must be executed on a valid display on a computer with a
with a video card which supports OpenCL, OpenGL, and OpenCL-OpenGL interop.
```

## Example usage

Execute SIMTOI on various data sets using a pre-defined model file and the
levmar minimization engine:

```
simtoi -d data_0 [-d data_1 ... -d data_n] -m model.json -e levmar
```