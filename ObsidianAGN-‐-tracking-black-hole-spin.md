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