## Installing on Mac OS X

I've done this on my macbook pro (2020 M1) and mac pro (2023 M2 Pro).

1. To install grackle, use the kiara branch with crackle and use [Make.mach.macbook](https://www.dropbox.com/scl/fi/x0sdubniy1nhcocybuuxb/Make.mach.macbook?rlkey=5y4e4zk9oigu4uxqrxs9vomjy&dl=0) (modified for your flavour of home-brew).

2. To configure swiftsim_kiara, modify the [configure.ac](https://www.dropbox.com/scl/fi/gljz8sl1ciaa8dihq3cw5/configure.ac_for_macosx?rlkey=uklilrwa3ck7ir60ut9qypvmw&dl=0) as recommended by Balu but omitting 

> `-Wl,-rpath=$with_grackle/lib` 

Use 

> `GRACKLE_LIBS="-L$with_grackle/lib -lgrackle"` 

and  

```
./configure --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=${HOME}/Codes/grackle_kiara --with-fftw=/opt/homebrew/Cellar/fftw/3.3.10_2 --with-gsl=/opt/homebrew/Cellar/gsl/2.8/ --disable-compiler-warnings --disable-doxygen-doc --disable-hand-vec
```

The final set of options are necessary for compiling on Mac OS X with a clang based compiler.

Note that I found it necessary to set the following environment variables on my mac pro so the compiler could pick up the correct header files;

```
export C_INCLUDE_PATH=$(xcrun --show-sdk-path)/usr/include        
export CPLUS_INCLUDE_PATH=$(xcrun --show-sdk-path)/usr/include
```

## Installing on Pawsey Setonix

Make sure the following modules are loaded;

```
module load cray-mpich/8.1.32 fftw/3.3.10 gsl/2.8 cray-hdf5/1.12.2.11
```

1. To install grackle, use the kiara branch with crackle and use [Make.mach.setonix](https://www.dropbox.com/scl/fi/e3qse8y2o9cbgi9oj9hdd/Make.mach.setonix?rlkey=g8wok6v2vgo20up2udj0fo6k6&dl=0).

2. To configure swiftsim_kiara, modify the [configure.ac](https://www.dropbox.com/scl/fi/yd5sa3zwodp5ixewauw93/configure.ac_for_setonix?rlkey=8idzc7fia18llw6hri6qcwcjo&dl=0) as recommended by Balu.

3. Configure with

```
./configure LIBS="-lmetis" CFLAGS="-O2 -Wno-stringop-overflow" --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=/software/projects/pawsey1164/cpower/grackle_kiara --with-parmetis --with-fftw
```

4. To run, use this [bash submission script](https://www.dropbox.com/scl/fi/dmbk36c5gbvlu37odtfzm/submit_on_setonix.bash?rlkey=lir2yvnvvc15i1jkkoxn0tfrj&dl=0) which uses 64 cores on a node - 2 MPI ranks and 32 threads per rank.

## Installing on Ngarrgu Tindebeek

Make sure the following modules are loaded;

```
module load gompi/2021a fftw/3.3.9 gsl/2.7 hdf5/1.10.7 parmetis/4.0.3
```

1. To install grackle, use the kiara branch with crackle and use [Make.mach.nt](https://www.dropbox.com/scl/fi/u0loa5f1xd0q9pnut4x09/Make.mach.nt?rlkey=5adfikmpljqvoz8a9n2iikym2&dl=0).

2. To configure swiftsim_kiara, modify the [configure.ac](https://www.dropbox.com/scl/fi/fii6u2dd1b4v2114fb7vk/configure.ac_for_nt?rlkey=w65u4gw1vg8gxu37vhgmg79ul&dl=0) as recommended by Balu.

3. Configure with

```
./configure LIBS="-lmetis" CFLAGS="-O2 -Wno-stringop-overflow" --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=${HOME}/Codes/grackle_kiara --with-parmetis --with-fftw
```

4. To run, use this [bash submission script](https://www.dropbox.com/scl/fi/x63knnvmcni3hqi5nbgvw/submit_on_nt.bash?rlkey=e5qa3t4okseqz6ivwyserkjql&dl=0) which uses 32 cores on a node - 8 MPI ranks and 4 threads per rank. 
