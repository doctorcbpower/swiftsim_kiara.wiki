## Dust production
In `feedback.c`, dust is produced in the function,
```
void feedback_dust_production_condensation(
                            struct spart* sp,
                            double star_age,
                            const struct feedback_props* fb_props,
                            double delta_metal_mass[chemistry_element_count]) 
```
The age of the star is used to separate SNeII from AGB stars. At this point,
```
const double C_minus_O = delta_metal_mass[chemistry_element_C] - delta_metal_mass[chemistry_element_O];
```
picks out AGB stars with C/O>1. Equation (1) of Li et al. (2021) corresponds to,
```
sp->feedback_data.delta_dust_mass[chemistry_element_C] = 
        fb_props->delta_AGBCOG1[chemistry_element_C] * 
	        (delta_metal_mass[chemistry_element_C] 
            - 0.75 * delta_metal_mass[chemistry_element_O]);
```
which is true for AGB stars with C/O>1, while for C/O<1, AGB and SNeII contributions are captured by,
```
    if (star_age > 100.) {
      delta_table = fb_props->delta_AGBCOL1;
    }
    else {
      delta_table = fb_props->delta_SNII;
    }

    ...

    for (k = chemistry_element_He; k < chemistry_element_count; k++) {
      if (k == chemistry_element_O) {/* O in oxide of Mg, Si, S, Ca, (Ti), Fe */
        sp->feedback_data.delta_dust_mass[k] = 
            16.0 * (delta_table[chemistry_element_Mg] * 
                        delta_metal_mass[chemistry_element_Mg] / 24.305 
                    + delta_table[chemistry_element_Si] * 
                          delta_metal_mass[chemistry_element_Si] / 28.0855
                    + fb_props->delta_AGBCOL1[chemistry_element_S] * 
                          delta_metal_mass[chemistry_element_S] / 32.065
                    + fb_props->delta_AGBCOL1[chemistry_element_Ca] * 
                          delta_metal_mass[chemistry_element_Ca] / 40.078
                    + fb_props->delta_AGBCOL1[chemistry_element_Fe] * 
                          delta_metal_mass[chemistry_element_Fe] / 55.845); 
```
This corresponds to Equations 2 and 3 in Li et al. (2021), and Equations 1 to 3 in Li et al. (2019).

## Chemistry
In `chemistry_iact.h`, function `void firehose_evolve_particle_sym`, dust is spread across neighbouring particles using the same weighting that is used for metals.
```
/* Spread dust masses between particles */
  const float pi_dust_mass = pi->cooling_data.dust_mass;
  const float pj_dust_mass = pj->cooling_data.dust_mass;

  const float dust_wt_ii = pii_weight * pi_dust_mass;
  const float dust_wt_ij = pij_weight * pi_dust_mass;
  const float dust_wt_ji = pji_weight * pj_dust_mass;
  const float dust_wt_jj = pjj_weight * pj_dust_mass;

  const float new_pi_dust_mass = dust_wt_ii + dust_wt_ij;
  const float new_pj_dust_mass = dust_wt_ji + dust_wt_jj;
  chi->dm_dust += new_pi_dust_mass - pi_dust_mass;
  chj->dm_dust += new_pj_dust_mass - pj_dust_mass;

  /* Spread individual dust elements */
  for (int elem = 0; elem < chemistry_element_count; ++elem) {
    /* Exchange metals */
    const float term_ii = wt_ii * chi->metal_mass_fraction[elem];
    const float term_ij = wt_ij * chj->metal_mass_fraction[elem];
    const float term_jj = wt_jj * chj->metal_mass_fraction[elem];
    const float term_ji = wt_ji * chi->metal_mass_fraction[elem];

    const float old_pi_Z_mass = mi * chi->metal_mass_fraction[elem];
    const float new_pi_Z_mass = term_ii + term_ij;
    const float old_pj_Z_mass = mj * chj->metal_mass_fraction[elem];
    const float new_pj_Z_mass = term_jj + term_ji;

    chi->dm_Z[elem] += new_pi_Z_mass - old_pi_Z_mass;
    chj->dm_Z[elem] += new_pj_Z_mass - old_pj_Z_mass;

    /* Exchange dust metals */
    const float pi_dust_frac = pi->cooling_data.dust_mass_fraction[elem];
    const float pj_dust_frac = pj->cooling_data.dust_mass_fraction[elem];

    /* Particle i */
    const float old_pi_dust_mass_Z = pi_dust_frac * pi_dust_mass;

    const float dust_term_ii = dust_wt_ii * pi_dust_frac;
    const float dust_term_ij = dust_wt_ij * pj_dust_frac;
    const float new_pi_dust_mass_Z = dust_term_ii + dust_term_ij;

    chi->dm_dust_Z[elem] += new_pi_dust_mass_Z - old_pi_dust_mass_Z;

    /* Particle j */
    const float old_pj_dust_mass_Z = pj_dust_frac * pj_dust_mass;

    const float dust_term_jj = dust_wt_jj * pj_dust_frac;
    const float dust_term_ji = dust_wt_ji * pi_dust_frac;
    const float new_pj_dust_mass_Z = dust_term_jj + dust_term_ji;

    chj->dm_dust_Z[elem] += new_pj_dust_mass_Z - old_pj_dust_mass_Z;
```
## Dust Destruction
In `black_holes_iact.h`, function `void runner_iact_nonsym_bh_gas_feedback`, dust destruction is modelled as follows;
```
   /* Destroy all dust in ADAF-"touched" gas and the jet */
    if (jet_flag || E_inject > 0.) {
#if COOLING_GRACKLE_MODE >= 2
      const float old_dust_mass = pj->cooling_data.dust_mass;
      pj->cooling_data.dust_mass = 0.f;
      float new_Z_total = 0.f;
      pj->chemistry_data.metal_mass_fraction_total = 0.f;
      for (int elem = chemistry_element_He; 
              elem < chemistry_element_count; ++elem) {
        const float old_metal_mass_elem = 
            pj->chemistry_data.metal_mass_fraction[elem] * hydro_get_mass(pj);
        const float old_dust_mass_elem =
            pj->cooling_data.dust_mass_fraction[elem] * old_dust_mass;

        pj->chemistry_data.metal_mass_fraction[elem] = 
            (old_metal_mass_elem + old_dust_mass_elem) / hydro_get_mass(pj);

        if (elem != chemistry_element_H && elem != chemistry_element_He) {
          new_Z_total += pj->chemistry_data.metal_mass_fraction[elem];
        }

        pj->cooling_data.dust_mass_fraction[elem] = 0.f;
      }

      pj->chemistry_data.metal_mass_fraction_total = new_Z_total;
#endif
    }
```

## I/O

Dust parameters are declared in `cooling/KIARA/cooling_properties.h`. Note that,
```
*! For dust model, need self-enrichment up to a small metallicity to kick-start dust */
  double self_enrichment_metallicity;
```
In `cooling_io.h`,
```
/* These are dust parameters for KIARA's dust model (MODE>=2); irrelevant otherwise */
  cooling->dust_destruction_eff =
      parser_get_opt_param_double(parameter_file, 
                                  "KIARACooling:dust_destruction_eff", 0.3);

  cooling->dust_sne_coeff =
      parser_get_opt_param_double(parameter_file, 
                                  "KIARACooling:dust_sne_coeff", 1.0);

  cooling->dust_sne_shockspeed =
      parser_get_opt_param_double(parameter_file, 
                                  "KIARACooling:dust_sne_shockspeed", 100.0);

  cooling->dust_grainsize =
      parser_get_opt_param_double(parameter_file, 
                                  "KIARACooling:dust_grainsize", 0.1);

  cooling->dust_growth_densref =
      parser_get_opt_param_double(parameter_file, 
                                  "KIARACooling:dust_growth_densref", 2.3e-20);

  cooling->dust_growth_tauref =
      parser_get_opt_param_double(parameter_file, 
                                  "KIARACooling:dust_growth_tauref", 1.0);
```
Dust properties such as mass, temperature, and mass fraction, are defined in `cooling_struct.h` and are part of the `struct cooling_part_data`.

In `cooling.c`, the dust is coupled to grackle.


## Modelling the growth of dust grains
