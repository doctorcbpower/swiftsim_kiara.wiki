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
## Modelling the growth of dust grains