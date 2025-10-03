## Installation Notes
1. [Mac OS X](Installation-Notes#installing-on-mac-os-x)
2. [Pawsey Setonix](Installation-Notes#installing-on-pawsey-setonix)
3. [Ngarrgu Tindebeek](Installation-Notes#installing-on-ngarrgu-tindebeek)

## Test run data
1. Here is the parameter file - [swimba_s12.5n128.yml](https://www.dropbox.com/scl/fi/fyd567uteiqrf6ju5ml1n/swimba_s12.5n128.yml?rlkey=hqqaccwpsqdd5tclylqyni8dd&dl=0)
2. Here are the ICs - [ics_m12.5n128_jenny.hdf5](https://www.dropbox.com/scl/fi/hhftsinui19iioaextpi0/ics_m12.5n128_jenny.hdf5?rlkey=z7k3txbeui7e68lfiu8bu1xlk&dl=0)

Note that you'll need to edit parts of the parameter file to correctly pick up the path to the ICs, as well as paths to cooling functions, etc... That will be machine specific.

3. Here is a script to convert AGORA ICs to SWIFT (and GADGET4, and Arepo) format - [convert_agora.py](https://www.dropbox.com/scl/fi/y1ceupwg36wglus0a2jbw/convert_agora.py?rlkey=2ictvu74bbv3unb1q09vd9hgx&dl=0) - you'll need my analysistools module installed.

4. Here are low resolution AGORA disc ICs - contains a gas and stellar disc, a bulge, and a halo - [agore_galaxy_low_swift.hdf5](https://www.dropbox.com/scl/fi/6izwv4hdclq2npdy5aem1/agora_galaxy_low_swift.hdf5?rlkey=gbdp70ashs1rv3xxo6vaoezd5&dl=0)

## Active Branches
### ObsidianAGN - spin-dependent feedback
1. [Initialise the black hole](Home#initialise-the-black-hole)
### Kiara - tracking dust evolution
1. 

## Notes for modifying SWIFT

1. The files to work on have .h suffixes - they contain both function prototypes and inline implementations.

2. Code is compiled wherever the header is included - no need separate .c files. 

3. This allows for easy switching of subgrid models via preprocessor macros, and because everything is resolved at compile-time, there are no linker issues with multiple BH modules.

4. The static inline keyword in the .h files tells the compiler to include this function wherever the header is included, and avoids multiple-definition errors at link time.

5. To add new functionality, we can do it directly in .h either as static inline if small & self-contained, or as extern prototypes pointing to .c files if we want to separate logic.

6. In src/black_holes.h, there is a call to the relevant black_holes.h file in black_holes/MODEL - this then ensures that changes we make can be localised in the MODEL subdirectory.

7. Default is the null case - where there is no black hole model called.

## Code Logic

1. The main simulation loop can be found in swift.c, which is the base directory of the code - the rest of the source files are in src.

2. struct black_holes_props black_holes_properties; uses the struct defined in black_holes/MODEL/black_hole_properties.h - the default behaviour is to assume no black holes, i.e. int with_black_holes = 0;; arguments are parsed to check if black holes are on, or it can be activated by defining one of the subgrid models.

3. Black hole properties are initialised using black_holes_props_init (around line 1250), which is done by calling the relevant black_holes/MODEL/black_hole_properties.h - it defines parameters using data from the parameter file.

4. The engine_policies are supplemented with engine_policy_black_holes, which are then used in calls to engine_init (which initialises the engine structure) and engine_config (which carries out configuration of base options, such as number of threads).

5. The relevant bit within the main simulation loop is engine_step (around line 1840), which can be found in src/engine.cat around line 2550. It sets up timesteps, identifies the min and max active timestep bins and then does updates to the cooling function, gravity, and hydro props (around line 2700).

6. The bit that activates the tasks (including black holes) is accessed via engine_prepare in const int drifted_all = engine_prepare(e);, which in turn calls engine_rebuild(e, repartitioned, 0);, which in turn calls engine_maketasks(e); in src/engine_maketasks.c. Here black hole specific tasks are added using engine_addtasks_send and engine_addtasks_recv, and made available to the scheduler via threadpool_map.

7. engine_launch then launches the tasks -

## Code Modifications

### Initialise the black hole

In `black_holes/Obsidian/black_hole_properties.h`, add the following

```
struct black_holes_props {}

float subgrid_seed_spin;
```

and 

```
black_hole_props_init() 

/* Get subgrid_seed_spin to initlialise BH spin on creation from a gas element */
   bp->subgrid_seed_spin = parser_get_param_float(params, "ObsidianAGN:subgrid_seed_spin");
   if ((bp->subgrid_seed_spin <= 0.) || (bp->subgrid_seed_spin > 1.)) {
     error("The BH seed spin parameter must be strictly between 0 and 1, "
         "not %f",
         bp->subgrid_seed_spin);
```
   

In `black_holes/Obsidian/black_holes.h` add the following,   

```
black_holes_first_init_bpart()
 
 /* CBP - allow for jet direction to follow angular momentum direction*/
 bp->jet_direction[0] = bp->angular_momentum_direction[0];
 bp->jet_direction[1] = bp->angular_momentum_direction[1];
 bp->jet_direction[2] = bp->angular_momentum_direction[2];
 /* End of CBP update */ - to black_holes_first_init_bpart.
```

and 

```
black_holes_create_from_gas()

 /* CBP - assume that black hole has small initial spin */
   bp->spin = props->subgrid_seed_spin;

   /* Generate a random unit vector for the spin direction */
   const float rand_cos_theta = 2. * (0.5 - random_unit_interval(bp->id, ti_current, random_number_BH_spin));
   const float rand_sin_theta = sqrtf(max(0., (1. - rand_cos_theta) * (1. + rand_cos_theta)));
   const float rand_phi =  2. * M_PI * random_unit_interval(bp->id * bp->id, ti_current, random_number_BH_spin);

   bp->angular_momentum_direction[0] = rand_sin_theta * cos(rand_phi);
   bp->angular_momentum_direction[1] = rand_sin_theta * sin(rand_phi);
   bp->angular_momentum_direction[2] = rand_cos_theta;

   /* Point the jets in the same direction to begin with */
   bp->jet_direction[0] = bp->angular_momentum_direction[0];
   bp->jet_direction[1] = bp->angular_momentum_direction[1];
   bp->jet_direction[2] = bp->angular_momentum_direction[2];

   /* End of CBP update */ 
```
In `black_holes/Obsidian/black_holes_part.h` add the following,   
```
struct black_holes_props{}

/*! CBP - BH dimensionless spin */
  float spin;

  /*! CBP - normalized spin/angular momentum vector of the BH */
  float angular_momentum_direction[3];

  /*! CBP - current jet direction. */
  float jet_direction[3];
```

Note that you'll need to add `ObsidianAGN:subgrid_seed_spin` to the parameter file (with a value between 0 and 1).