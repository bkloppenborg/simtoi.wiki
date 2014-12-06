Support for SIMTOI on Apple devices is incomplete. We have successfully
built and used `liboi` on Intel HD Graphics 40000 devices; however, there
are a few lingering OpenGL issues that prohibit `SIMTOI` from executing
correctly on OSX
([see issue 101](https://github.com/bkloppenborg/simtoi/issues/101)).
The `SIMTOI` developers do not have direct access to Apple hardware, therefore
we would be grateful to anyone who could assist with development on this
platform.

## liboi

### Prerequisites

OS X uses clang as its default compiler and /opt/local/bin/gcc is a wrapper 
for clang, and not actually a true gcc. clang support of C++11 is spotty so 
it is advised to use gcc 4.7 instead.

    sudo port install gcc47
    sudo port install cmake cfitsio git qt4-mac glm

Please note, depending on the status of QT within macport, you may also need to 
install the `qt4-mac-devel` package.

Next you will need to download and install ccfits. You can do this using commands
similar to the following:

```
wget http://heasarc.gsfc.nasa.gov/fitsio/CCfits/CCfits-2.4.tar.gz
tar xvzf CCfits-2.4.tar.gz
cd CCfits
```

At this point you need to specify that you want to use the Macports gcc compiler and not clang:

```
export CC=/opt/local/bin/gcc-mp-4.7
export CXX=/opt/local/bin/g++-mp-4.7

./configure --prefix=/opt/local --with-cfitsio=/opt/local
make
sudo make install
```

## SIMTOI

Get a copy of the source code and compile

```
git clone https://github.com/bkloppenborg/simtoi.git
cd simtoi
git submodule update --init
cd build
cmake ..
make
```

During the `cmake ..` step CMake will attempt to find the necessary libraries. It may generate errors if something is not found. The error messages are often clear, but sometimes a bit cryptic. If you need help, please ask.

Please note that you can compile SIMTOI using multiple cores by specifying `make -jN` where `N` is the number of cores in your machine.

### Additional minimization engines

By default `SIMTOI` ships with a few minimization engines built-in; however, additional 
SIMTOI has optional support for several minimization engines. Please see the [minimization engine](Minimization-Engines) page for additional installation instructions.