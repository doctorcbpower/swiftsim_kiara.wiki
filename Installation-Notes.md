## Installing on Mac OS X

I've done this on my macbook pro (2020 M1).

1. To install grackle, use the kiara branch with crackle and use Make.mach.darwin (modified for your flavour of home-brew).

2. To configure swiftsim_kiara, modify the configure.ac as recommended by Balu but omitting 

> `-Wl,-rpath=$with_grackle/lib` 

Use 

> `GRACKLE_LIBS="-L$with_grackle/lib -lgrackle"` 

and  

> `./configure --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=${HOME}/Codes/grackle_kiara --with-fftw=/opt/homebrew/Cellar/fftw/3.3.10_2 --with-gsl=/opt/homebrew/Cellar/gsl/2.8/ --disable-compiler-warnings --disable-doxygen-doc --disable-hand-vec`.

The final set of options are necessary for compiling on Mac OS X with a clang based compiler.

## Installing on Pawsey Setonix

Make sure the following modules are loaded;

> module load cray-mpich/8.1.32 fftw/3.3.10 gsl/2.8 cray-hdf5/1.12.2.11

1. To install grackle, use the kiara branch with crackle and use Make.mach.setonix.

2. To configure swiftsim_kiara, modify the configure.ac as recommended by Balu.

3. Configure with

> ./configure LIBS="-lmetis" CFLAGS="-O2 -Wno-stringop-overflow" --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=/software/projects/pawsey1164/cpower/grackle_kiara --with-parmetis --with-fftw

4. To run, use this submission script which uses 64 cores on a node - 2 MPI ranks and 32 threads per rank.

## Installing on Ngarrgu Tindebeek