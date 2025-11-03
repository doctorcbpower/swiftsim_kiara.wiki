## Dust production
In `feedback.c`, dust is produced in the function,
```
void feedback_dust_production_condensation(
                            struct spart* sp,
                            double star_age,
                            const struct feedback_props* fb_props,
                            double delta_metal_mass[chemistry_element_count]) 
```
Here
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
This corresponds to Equations 2 and 3 in Li et al. (2021).

## Modelling the growth of dust grains