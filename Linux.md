# Gunrock for Linux

This page covers the process of getting Essentials for Linux and how one may run the provided examples. We do not provide a compiled binary of Essentials/Gunrock for any environment.

## Minimum Requirements
- [NVIDIA CUDA Supported Linux Distros](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#system-requirements), our development is on Ubuntu 18.04 and 20.04.
- Supported GCC, G++ (also listed in Table 1. Native Linux Distribution Support).
- [CUDA](https://developer.nvidia.com/cuda-toolkit) 11.2 or higher, the latest CUDA version is recommended.
- [CMake](https://github.com/Kitware/CMake/) version 3.20.1 or higher.
- [Thrust](https://github.com/NVIDIA/thrust), [CUB](https://github.com/NVIDIA/cub), [ModernGPU](https://github.com/moderngpu/moderngpu), and [CXXOpts](https://github.com/jarro2783/cxxopts) ([automatically downloaded using cmake](https://github.com/gunrock/gunrock/tree/master/cmake)).

## Optional Dependencies
- [GoogleTest](https://github.com/google/googletest) (automatically downloaded when using cmake with flag `-DESSENTIALS_BUILD_TESTS=ON`)
- [NVBench](https://github.com/NVIDIA/nvbench) (automatically downloaded when using cmake with flag `-DESSENTIALS_BUILD_BENCHMARKS=ON`)

## Download

- Clone using `git`
```bash
git clone https://github.com/gunrock/gunrock.git
```
- Download ZIP
```bash
wget --no-check-certificate https://github.com/gunrock/gunrock/archive/refs/heads/master.zip
unzip master.zip
```

## Building Essentials
- Once you have the correct `cmake` version installed, which can be checked by `cmake --version`, follow the following steps:

```bash
cd gunrock
mkdir build && cd build
cmake [{-D <var>=<value>}...] ..
```

- [🌟] Using `cmake` with a variable/option:
```bash
cmake -DESSENTIALS_BUILD_TESTS=ON ..
```

- You can now build all applications using:
```bash
make
```
- [🌟] Or build a specific application by specifying its name after `make`:
```bash
make sssp
```
- [🌟] All binaries are found in `bin` in your `build` directory, to run an application:
```bash
./bin/sssp ../datasets/chesapeake/chesapeake.mtx
```
- [🌟] Sample output:
```bash
./bin/sssp ../datasets/chesapeake/chesapeake.mtx
Single Source = 0
GPU distances[:40] = 0 2 2 2 2 2 1 1 2 2 1 1 1 2 2 2 2 2 2 2 2 1 1 2 2 2 2 2 2 2 2 2 2 1 1 2 1 2 1
CPU Distances[:40] = 0 2 2 2 2 2 1 1 2 2 1 1 1 2 2 2 2 2 2 2 2 1 1 2 2 2 2 2 2 2 2 2 2 1 1 2 1 2 1
GPU Elapsed Time : 2.20403 (ms)
CPU Elapsed Time : 0.003 (ms)
Number of errors : 0
```

***
[🌟] Example command usage.