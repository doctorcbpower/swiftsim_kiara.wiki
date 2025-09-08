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

> `#!/bin/bash --login`

> `#SBATCH --job-name=KIARA_0`
> `#SBATCH --account=pawsey1164`
> `#SBATCH --ntasks=2		# Total number of MPI tasks`
> `#SBATCH --ntasks-per-node=2	# Number of MPI tasks per node`

> `## Pawsey recommends use as number of threads a multiple of 8 `
> `## (number of cores per chiplet of the AMD processor) for best `
> `## L3 cache utilisation.`
> `#SBATCH --cpus-per-task=32       # Number of threads per task`

> `#SBATCH --time=24:00:00`

> `module load cray-mpich/8.1.32 fftw/3.3.10 gsl/2.8 cray-hdf5/1.12.2.11`

> `# ---`
> `# OpenMP settings`
> `export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK   # Number of threads per task`
> `export OMP_PLACES=cores     #To bind threads to cores`
> `export OMP_PROC_BIND=close  #To bind (fix) threads (allocating them as close as `
> `possible). This option works together with the "places" indicated above, then: a`
> `llocates threads in closest cores.`
> `cpower@setonix-01:~> cat pawsey1164/kiara/submit.bash `
> `#!/bin/bash --login`

> `#SBATCH --job-name=KIARA_0`
> `#SBATCH --account=pawsey1164`
> `#SBATCH --ntasks=2		# Total number of MPI tasks`
> `#SBATCH --ntasks-per-node=2	# Number of MPI tasks per node`

> `## Pawsey recommends use as number of threads a multiple of 8 `
> `## (number of cores per chiplet of the AMD processor) for best `
> `## L3 cache utilisation.`
> `#SBATCH --cpus-per-task=32       # Number of threads per task`

> `#SBATCH --time=24:00:00`

> `module load cray-mpich/8.1.32 fftw/3.3.10 gsl/2.8 cray-hdf5/1.12.2.11`

> `# ---`
> `# OpenMP settings`
> `export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK   # Number of threads per task`
> `export OMP_PLACES=cores     #To bind threads to cores`
> `export OMP_PROC_BIND=close  #To bind (fix) threads (allocating them as close as possible). This option works together with the "places" indicated above, then: allocates threads in closest cores.`
>  
> `# ---`
> `# Set MPI related environment variables. (Not all need to be set)`
> `# Main variables for multi-node jobs (activate for multinode jobs)`
> `#export MPICH_OFI_STARTUP_CONNECT=1`
> `#export MPICH_OFI_VERBOSE=1`
> `#Ask MPI to provide useful runtime information (activate if debugging)`
> `#export MPICH_ENV_DISPLAY=1`
> `#export MPICH_MEMORY_REPORT=1`

> `# Workaround for avoiding Slingshot issues on shared nodes:`
> `export FI_CXI_DEFAULT_VNI=$(od -vAn -N4 -tu < /dev/urandom)`

> `cd $SLURM_SUBMIT_DIR`

> `EXEC=./swift_mpi`
> `PARAMS="--pin --obsidian --cosmology --threads=$OMP_NUM_THREADS"`
> `RESTART="--restart"`
> `PARAMFILE=./swimba_s12.5n128.yml`

> `# Run:`
> `srun -N $SLURM_JOB_NUM_NODES -n $SLURM_NTASKS -c $OMP_NUM_THREADS -m block:block:block ${EXEC} ${RESTART} ${PARAMS} ${PARAMFILE}`


## Installing on Ngarrgu Tindebeek