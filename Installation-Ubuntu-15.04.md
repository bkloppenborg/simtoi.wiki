Ubuntu 15.04 build and installation instructions
========

The following are the minimial installation and build instructions for
getting liboi and SIMTOI operational on Ubuntu 15.04. These instructions
were written on 2015-May-19 against

    liboi commit 8527da3be4c701acff502a78dd979071bda91447
    
and will only be updated for future versions by request.

## liboi

### Prerequisites

    sudo apt-get install build-essential g++ cmake libccfits0 libccfits-dev git
    sudo apt-get install libglu1-mesa libglu1-mesa-dev
    sudo apt-get install opencl-headers ocl-icd-opencl-dev ocl-icd-libopencl1

### NVIDIA GPUs

OpenCL on NVIDIA devices requires not only the NVIDIA drivers and OpenCL ICD, 
but also the Unified Virtual Memory kernel module to operate correctly.
All of this software can be installed using the following commands:

    sudo apt-get install nvidia-346 nvidia-opencl-icd-346 nvidia-346-uvm nvidia-modprobe nvidia-opencl-dev 
    sudo reboot

### AMD/ATI GPUs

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

### Intel GPUs

Due to a lack of OpenCL-OpenGL interoperability in the MESA OpenGL and Beignet OpenCL
drivers, Intel GPUs are not supported. There is a potential solution to this issue,
but it remains unimplemented. Follow [issue 103](https://github.com/bkloppenborg/simtoi/issues/103)
on the bug tracker for further details.

### Building

    git clone https://github.com/bkloppenborg/liboi.git
    cd liboi
    git submodule update --init
    cd build
    cmake ..
    make
    
### Verifying functionality

    cd liboi/bin
    ./liboi_tests
    ./liboi_benchmark

## SIMTOI

### Prerequisites

In addition to the perquisites for liboi, the following packages need to be
installed.

    sudo apt-get install libqt4-dev liblapack-dev libblas-dev libglm-dev

### Building

    git clone https://github.com/bkloppenborg/simtoi.git
    cd simtoi
    git submodule update --init
    cd build
    cmake ..
    make

### Additional minimization engines

By default `SIMTOI` ships with a few minimization engines built-in; however, 
SIMTOI has optional support for several minimization engines. Please see the [minimization engine](Minimization-Engines) page for additional installation instructions.