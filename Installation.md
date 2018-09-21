At present the only installation method for `SIMTOI` is compilation 
from source. Below we have a few documents which can help you get
`SIMTOI` running on your system. SIMTOI use the 
[OpenCL Interferometry Library (liboi)](https://github.com/bkloppenborg/liboi)
to compute interferometric quantities.
`liboi` is included as a git submodule, thus the prerequisites for SIMTOI also
solve all prerequisites for `liboi` too.

## Requirements

* A compiler with C++11 support (e.g. gcc/g++ v4.6.3 or later)
* A graphics card with OpenGL 3.3 (or later) and OpenCL 1.1 (or later)
    * Discrete cards from NVIDIA and ATI/AMD work well
    * Intel Integrated / HD / Iris graphics 
      [being tested](https://github.com/bkloppenborg/simtoi/issues/103)
    * AMD Integrated (APU / GCN) not tested
* OpenGL Mathematics Library (glm)
* cmake 2.8 or higher
* git
* LAPACK and BLAS libraries
* QT4 library
* cfitsio and ccfits libraries for FITS and OIFITS handling

Below are installation instructions for various operating systems:

## Apple

Due to a bug in how QT4 initalizes OpenGL contexts, SIMTOI will compile on
Apple machines, but it will not function. 
 A [solution has been proposed](https://github.com/bkloppenborg/simtoi/issues/101); 
however, it has not yet been implemented. 
If you are interested in helping fix this issue, please see the 
[contributing](Contributing) guidelines to the right.

* [OS X 10.9 Mavericks](Installation OS 10.9 Mavericks)

## Ubuntu Linux

* [Ubuntu 18.04](Installation-Ubuntu-18.04)
* [Ubuntu 16.04](Installation-Ubuntu-16.04)
* [Ubuntu 15.10](Installation-Ubuntu-15.10)
* [Ubuntu 15.04](Installation-Ubuntu-15.04)
* [Ubuntu 14.10](Installation-Ubuntu-14.10)
* [Ubuntu 14.04](Installation-Ubuntu-14.04)
* [Ubuntu 12.04](Installation-Ubuntu-12.04)