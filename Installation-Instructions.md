# Dependencies
- C++ Actor Framework
- TBB (Parallel Execution -- C++ Standard Library)
- NetCDF
- OpenBlas or LAPACK 
- Summa


# Linux


# macOS

The best way to install openBLAS, NetCDF, cmake is through homebrew:
```bash
brew install netcdf
brew install netcdf-fortran
brew install cmake
brew install openblas
```
Installing CAF locally can be done with:
```bash
git clone https://github.com/actor-framework/actor-framework.git
cd actor-framework
./configure --prefix=/usr/local/caf # Note: Change prefix to wherever you want caf installed
cd build
make -j 8
make install
```

Installing Sundials can be done with:
```bash
wget https://github.com/LLNL/sundials/releases/download/v7.0.0/sundials-7.0.0.tar.gz
tar -xzf sundials-7.0.0.tar.gz
cd sundials-7.0.0
mkdir build
cd build
cmake ../ -DBUILD_FORTRAN_MODULE_INTERFACE=ON -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=/usr/local/sundials #Note: Change -DCMAKE_INSTALL_PREFIX= to whereever you want sundials to be installed
make -j 4
make install
```

Compiling Summa-Actors:
```bash
git clone https://github.com/uofs-simlab/Summa-Actors.git
cd Summa-Actors/build/
git clone https://github.com/KyleKlenk/summa.git
cd v4_build_scripts
./build_v4_local.sh
```

If CMake produces errors regarding the finding of libraries, ensure that the CMAKE_PREFIX_PATH environment variable is set to the top-level of installed libraries.



