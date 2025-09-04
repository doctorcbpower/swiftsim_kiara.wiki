## Notes on installing on MacBook Pro

1. To install grackle, use the kiara branch with crackle and use Make.mach.darwin (modified for your flavour of home-brew).

2. To configure swiftsim_kiara, modify the configure.ac as recommended by Balu but omitting 

> `-Wl,-rpath=$with_grackle/lib` 

Use 

> `GRACKLE_LIBS="-L$with_grackle/lib -lgrackle"` 

and  

> `./configure --enable-mpi --with-subgrid=Obsidian --enable-obsidian-debugging-checks --with-hydro=gasoline --with-kernel=wendland-C2 --with-hdf5 --with-grackle=${HOME}/Codes/grackle_kiara --with-fftw=/opt/homebrew/Cellar/fftw/3.3.10_2 --with-gsl=/opt/homebrew/Cellar/gsl/2.8/ --disable-compiler-warnings --disable-doxygen-doc --disable-hand-vec`.

The final set of options are necessary for compiling on Mac OS X with a clang based compiler.

***

## Notes for modifying SWIFT

1. The files to work on have .h suffixes - they contain both function prototypes and inline implementations.

2. Code is compiled wherever the header is included - no need separate .c files. 

3. This allows for easy switching of subgrid models via preprocessor macros, and because everything is resolved at compile-time, there are no linker issues with multiple BH modules.

4. The static inline keyword in the .h files tells the compiler to include this function wherever the header is included, and avoids multiple-definition errors at link time.

5. To add new functionality, we can do it directly in .h either as static inline if small & self-contained, or as extern prototypes pointing to .c files if we want to separate logic.

6. In src/black_holes.h, there is a call to the relevant black_holes.h file in black_holes/MODEL - this then ensures that changes we make can be localised in the MODEL subdirectory.

7. Default is the null case - where there is no black hole model called.
