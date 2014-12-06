At present SIMTOI does not function on Apple OSX due to an error in how
QT Initalizes an OpenGL context ([see issue 101](https://github.com/bkloppenborg/simtoi/issues/101)).
Below are instructions that can get SIMTOI compiled, but the OpenGL context
creation stage will fail.

## 1.1 Apple/OSX 

Prior to installing `SIMTOI` follow the instructions for building and testing
[liboi](https://github.com/bkloppenborg/liboi) for your platform.

### 1.1.1 OpenGL and OpenCL

OpenGL and OpenCL come pre-installed with the system.
To be able to use OpenCL 1.1, you just need to use OS X 10.7 or higher.

Note however that support for SIMTOI on Intel Integrated or Intel Iris
graphics is currently being explored. We have successfully built and
used liboi on Intel HD Graphics 4000 devices; however, there are a few
lingering OpenGL issues which we must resolve.

### 1.1.2 Compiler and libraries

We have sucessfully used MacPorts to install the prerequisites for SIMTOI. 

### 1.1.2.1 gcc

OS X uses clang as its default compiler and /opt/local/bin/gcc is a
wrapper for clang, and not actually a true gcc. clang support of C++11
is spotty so it is advised to use gcc 4.7 instead.

### 1.1.2.2 Libraries

OS X already includes LAPACK and BLAS, so there is no need to install these.

    sudo port install cmake cfitsio git qt4-mac glm

Please note, depending on the status of QT within macport, you may also need 
to install the `qt4-mac-devel` package.

Next you will need to download and install ccfits. You can do this using 
commands similar to the following

    wget http://heasarc.gsfc.nasa.gov/fitsio/CCfits/CCfits-2.4.tar.gz
    tar xvzf CCfits-2.4.tar.gz
    cd CCfits

At this point you need to specify that you want to use the Macports gcc compiler
and not clang:

    export CC=/opt/local/bin/gcc-mp-4.7
    export CXX=/opt/local/bin/g++-mp-4.7

    ./configure --prefix=/opt/local --with-cfitsio=/opt/local
    make
    sudo make install
