## Operating Systems

Linux only

## Choose platform

hipBLAS is written with [HiP](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP) so it
 can run with [AMD's ROCM](https://radeonopencompute.github.io/)  or NVIDIA's CUDA hardware.

For AMD platform and Ubuntu, ROCM can be installed with `sudo apt-get install rocm`. For other platforms, see [install ROCM](https://radeonopencompute.github.io/install.html). To verify the installation see [install ROCM](https://radeonopencompute.github.io/install.html)

For NVIDIA platforms, please see the blog on the right side: [Setting up enviroment on NVIDIA platform](https://github.com/RadeonOpenCompute/rocBLAS/wiki/Setting-up-enviroment-on-NVIDIA-platform). 

## Dependencies

#### CMake 2.8 or later

On Ubuntu you can install [cmake](https://cmake.org/runningcmake/), cmake-gui, and ccmake with the following:
```
sudo apt-get update
sudo apt-get install cmake
sudo apt-get install cmake-gui
sudo apt-get install cmake-curses-gui
```
#### rocBLAS


## Download

Clone hipBLAS with the following. Here it is assumed you will clone hipBLAS into the directory ~/repos/hipBLAS. You can choose to clone into any directory of your choice. 
```
cd ~; mkdir -p repos; cd repos
git clone -b master https://github.com/AMDComputeLibraries/hipBLAS.git
```

## Configure
Configure using ccmake with the following:
```
mkdir ~/repos/hipBLAS-build
cd ~/repos/hipBLAS-build

cmake ../hipBLAS -DBUILD_LIBRARY=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-fPIC
```

## Build
Build with
```
cd ~/repos/hipBLAS-build
make -j VERBOSE=1 >& make.lib.out
```
## Libraries and include files

After a successful build, libraries `libhipblas-hcc.a` and will be in the directory `hipBLAS-build/library-package/lib`. To call rocBLAS routines you need to link to both libraries.

The include file `hipblas.h` will be in the directory `hipBLAS-build/library-package/include`.

## Example code


## Additional notes


#### [ROCM compatible CPU and GPUs](https://radeonopencompute.github.io/hardware.html)

Initially, rocBLAS optimization target is Fiji GPU, but it also runs on Hawaii GPUs.  If users' GPU is Fiji, users do not need to do anything.  If Hawaii, as required by HIP, users need to define an environment variable "ROCM_TARGET=hawaii".

#### Known issues
* 

