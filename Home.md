## Notes on installing on MacBook Pro

1. To install grackle, use the kiara branch with crackle and use the following as Make.mach.macbook.

> `#-----------------------------------------------------------------------`
> `# Install paths (local variables)`
> `#-----------------------------------------------------------------------`

> `LOCAL_PACKAGES       = /opt/homebrew`

> `LOCAL_FC_INSTALL     = $(LOCAL_PACKAGES)/Cellar/gcc/14.2.0_1/lib/gcc/14/`
> `LOCAL_HDF5_INSTALL   = $(LOCAL_PACKAGES)/Cellar/hdf5/1.14.6/`
> `LOCAL_SZIP_INSTALL   = $(LOCAL_PACKAGES)`

> `#-----------------------------------------------------------------------`
> `# Compiler settings`
> `#-----------------------------------------------------------------------`

> `MACH_CPP       = /usr/bin/cpp`

> `MACH_CC_NOMPI  = gcc-14  # C compiler when not using MPI`
> `MACH_CXX_NOMPI = g++-14 # C++ compiler when not using MPI`
> `MACH_FC_NOMPI  = gfortran-14 # Fortran 77 compiler when not using MPI`
> `MACH_F90_NOMPI = gfortran-14 # Fortran 90 compiler when not using MPI`
> `MACH_LD_NOMPI  = gcc-14 # Linker when not using MPI`

> `MACH_LIBTOOL   = glibtool`

> `#-----------------------------------------------------------------------`
> `# Machine-dependent defines`
> `#-----------------------------------------------------------------------`

> `# Note: When compiling against HDF5 version 1.8 or greater, you need to`
> `# compile HDF5 with --with-default-api-version=v16, or grackle with`
> `# -DH5_USE_16_API.`

> `MACH_DEFINES   = -DLINUX -DH5_USE_16_API `

> `#-----------------------------------------------------------------------`
> `# Compiler flag settings`
> `#-----------------------------------------------------------------------`

> `MACH_OMPFLAGS = # OpenMP flags`
> `MACH_CPPFLAGS = -P -traditional `
> `MACH_CFLAGS   = -m64`
> `MACH_CXXFLAGS =`
> `MACH_FFLAGS   = -m64 -fno-second-underscore -ffixed-line-length-132`
> `MACH_F90FLAGS = -m64 -fno-second-underscore`
> `MACH_LDFLAGS  = -lstdc++ -lc`


> `#-----------------------------------------------------------------------`
> `# Optimization flags`
> `#-----------------------------------------------------------------------`

> `MACH_OPT_WARN        = -Wall -g`
> `MACH_OPT_DEBUG       = -g`
> `MACH_OPT_HIGH        = -O2`
> `MACH_OPT_AGGRESSIVE  = -O3`

> `#-----------------------------------------------------------------------`
> `# Includes`
> `#-----------------------------------------------------------------------`

> `LOCAL_INCLUDES_HDF5   = -I$(LOCAL_HDF5_INSTALL)/include`

> `MACH_INCLUDES         = $(LOCAL_INCLUDES_HDF5)`

> `#-----------------------------------------------------------------------`
> `# Libraries`
> `#-----------------------------------------------------------------------`

> `LOCAL_LIBS_MACH   = -L$(LOCAL_FC_INSTALL) -lgfortran `
> `LOCAL_LIBS_HDF5   = -L$(LOCAL_HDF5_INSTALL)/lib -lhdf5`

> `MACH_LIBS        = $(LOCAL_LIBS_HDF5) $(LOCAL_LIBS_MACH) `

> `#-----------------------------------------------------------------------`
> `# Installation`
> `#-----------------------------------------------------------------------`

> `MACH_INSTALL_PREFIX = $(HOME)/Codes/grackle_kiara/`
> `MACH_INSTALL_LIB_DIR =`
> `MACH_INSTALL_INCLUDE_DIR =`

2. To configure swiftsim_kiara, modify the configure.ac as recommended by Balu but omitting 

> `-Wl,-rpath=$with_grackle/lib` 

Use 

> `GRACKLE_LIBS="-L$with_grackle/lib -lgrackle"` 

and  

> `./configure --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=${HOME}/Codes/grackle_kiara --with-fftw=/opt/homebrew/Cellar/fftw/3.3.10_2 --with-gsl=/opt/homebrew/Cellar/gsl/2.8/ --disable-compiler-warnings --disable-doxygen-doc --disable-hand-vec`.

The final set of options are necessary for compiling on Mac OS X with a clang based compiler