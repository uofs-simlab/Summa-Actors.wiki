We highly recommend using version 4.x.x of SUMMA-Actors, however, if you must use SUMMA version 3.x.x here are the instruction for doing so:

### Dependencies
  * g++
  * gfortran
  * [OpenBLAS](https://github.com/xianyi/OpenBLAS)
  * [NetCDF-Fortran](https://github.com/Unidata/netcdf-fortran)
  * NetCDF-C 
  * [tbb](https://github.com/oneapi-src/oneTBB) (Threading Building Blocks) 
  * [C++ Actor Framework (1.0.0)](https://github.com/actor-framework/actor-framework/releases/tag/1.0.0)

### Version 3.x.x Build Instructions
  1) git clone https://github.com/uofs-simlab/Summa-Actors.git
  2) cd Summa-Actors/build
  3) git clone https://github.com/CH-Earth/summa.git
  4) cd build_scripts/
  5) Modify the `build.sh` script to match your system.
  6) ./build.sh
