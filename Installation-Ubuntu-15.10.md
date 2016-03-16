Ubuntu 15.04 build and installation instructions
========

The following are the minimal installation and build instructions for
getting liboi and SIMTOI operational on Ubuntu 15.04. These instructions
were written on 2016-Mar-16 against

    liboi commit b57d7df0d403fa7b1c8b7285b08195deabb18413
    
and will only be updated for future versions by request.

## 1. Prerequisites

The following software must be installed on your machine to build SIMTOI:

    sudo apt-get install build-essential g++ cmake git libccfits-dev
    sudo apt-get install libglu1-mesa libglu1-mesa-dev
    sudo apt-get install opencl-headers ocl-icd-opencl-dev ocl-icd-libopencl1
    sudo apt-get install libqt4-dev liblapack-dev libblas-dev libglm-dev

Please note that `CCfits` on Ubuntu 15.10 is compiled with `g++5`, thus you must
use `g++5` to compile SIMTOI in order for linking to succeed.

For the QT5 branch of SIMTOI

    sudo apt-get install qt5-default

If you receive an error during compilation indicating that `CL/cl.hpp` is missing,
you can grab a copy of it 
[from the Khronos website](https://www.khronos.org/registry/cl/api/1.2/cl.hpp) and
place it in `/usr/include/CL/`

### 1.1 NVIDIA GPUs

We suggest installing the latest version of CUDA (which also packages OpenCL) from the
[NVIDIA developers center](https://developer.nvidia.com/cuda-downloads).

### 1.2 AMD/ATI GPUs

At present Ubuntu does not distribute both the OpenGL and OpenCL drivers for 
AMD/ATI GPUs/CPUs. To install the OpenGL drivers you can use the package
manager:

    sudo apt-get install fglrx fglrx-amdcccle

The OpenCL drivers are packaged as part of the  
[AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/).
Simply download the appropriate compressed file for your architecture,
extract it (using `bunzip2` or similar commands) and install the resulting
files using a command similar to the following:

    sudo ./Install-AMD-APP.sh

After both drivers are installed, reboot your machine

    sudo reboot

### 1.3 Intel GPUs

Due to a lack of OpenCL-OpenGL interoperability in the MESA OpenGL and Beignet OpenCL
drivers, Intel GPUs are not supported. There is a potential solution to this issue,
but it remains unimplemented. Follow [issue 103](https://github.com/bkloppenborg/simtoi/issues/103)
on the bug tracker for further details.

## 2. Building

    git clone https://github.com/bkloppenborg/simtoi.git
    cd simtoi
    git submodule update --init
    cd build
    cmake ..
    make

## 3. Additional minimization engines

By default `SIMTOI` ships with a few minimization engines built-in; however, 
SIMTOI has optional support for several minimization engines. Please see the [minimization engine](Minimization-Engines) page for additional installation instructions.