At present the only installation method for `SIMTOI` is compilation 
from source. Below we have a few documents which can help you get
`SIMTOI` running on your system. SIMTOI depends on the
[OpenCL Interferometry Library (liboi)](https://github.com/bkloppenborg/liboi)
therefore the instructions for `liboi` have been merged with the
`SIMTOI` instructions.

## Requirements

* A compiler with C++11 support (e.g. gcc/g++ v4.6.3 or later)
* A graphics card with OpenCL 1.1 (or later)
* OpenGL Mathematics Library (glm)
* cmake 2.8 or higher
* git
* LAPACK and BLAS libraries
* QT4 library
* cfitsio and ccfits libraries for FITS and OIFITS handling

Below are installation instructions for various operating systems:

## Apple

Due to a bug in how QT4 initalizes OpenGL contexts, SIMTOI presently does not
function on Apple machines. A [solution has been proposed](https://github.com/bkloppenborg/simtoi/issues/101); however, it has not
yet been implemented. If you are interested in contributing, please
see the 
[developer installation instructions for OS 10.9](Installation OS 10.9 Mavericks)

## Ubuntu Linux

* [Ubuntu 14.10](Installation-Ubuntu-14.10)
* [Ubuntu 14.04](Installation-Ubuntu-14.04)
* [Ubuntu 12.04](Installation-Ubuntu-12.04)