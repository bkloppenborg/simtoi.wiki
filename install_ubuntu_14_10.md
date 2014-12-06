## 1.2 Debian-based GNU/Linux (including Ubuntu)

Prior to installing `SIMTOI` follow the instructions for building and testing
[liboi](https://github.com/bkloppenborg/liboi) for your platform.

### 1.2.1 OpenGL and OpenCL

To enable OpenCL-OpenGL interoperability you should also install the
mesa OpenGL library and the basic OpenCL headers:

     sudo apt-get install libglu1-mesa libglu1-mesa-dev opencl-headers

For OpenCL capabilities you need to install drivers for your device,
and an OpenCL Installable Client Driver (ICD) loader, which are vendor
dependent:

#### 1.2.1.1 NVIDIA

On NVidia hardware, simply install the video card drivers (either from your
package manager or from NVidia directly) which also contain the OpenGL and 
OpenCL libraries.

     sudo apt-get install nvidia-331 nvidia-opencl-icd-331 nvidia-331-uvm nvidia-modprobe nvidia-opencl-dev 

where you should (probably) choose the most current drivers rather than the 
`nvidia-331` branch. 

If you prefer, you can also install download the drivers directly from the 
NVIDIA website instead.

#### 1.2.1.2 AMD GPUs and AMD CPUs:

On ATI hardware the installation is a multi-stage process. First install
the video card drivers.

    sudo apt-get install fglrx fglrx-dev

Next you need to download and install the 
[AMD APP SDK](http://developer.amd.com/tools/heterogeneous-computing/amd-accelerated-parallel-processing-app-sdk/).

#### 1.2.1.3 Intel CPUs and GPUs

Neither CPUs or Intel GPUs are fully supported at this time. Please contact us
if you wish to assist with development on these platforms.

### 1.2.2 Compiler and libraries

Recent version of Debian-based GNU/Linux should meet the requirements of C++11
support for their gcc/g++ compiler.

All the libraries can be installed with:

    sudo apt-get install build-essential g++ cmake libccfits0 libccfits-dev git libqt4-dev liblapack-dev libblas-dev libglu1-mesa libglu1-mesa-dev libglm-dev

# 2. Installation