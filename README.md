# Infection and removal dates from two controlled epidemics

Two unit-level tables from culled livestock epidemics. Each row is one farm, with an infection date (or a stated proxy for it) and a removal date.

| File | Outbreak | Units | Source | Licence of the source |
|---|---|---|---|---|
| `donnees/h7n7_pays_bas_2003_elevages.csv` | Highly pathogenic avian influenza H7N7, Netherlands, 2003 | 241 farms | Boender et al. (2007), Dataset S1 | Creative Commons Attribution |
| `donnees/fmd_uk2001_durham_morelli2012_15_fermes.csv` | Foot-and-mouth disease, Durham area, United Kingdom, 2001 | 15 premises | Morelli et al. (2012), Data S4 | CC BY 4.0 |

## H7N7, Netherlands 2003

Dataset S1 of Boender et al. (2007) gives, for each of the 241 infected farms, one status letter per day over 77 days: S susceptible, B infected that day, E latent, I infectious, R removed. The table here converts those letters into one row per farm and reproduces the source exactly (same counts of each letter over the 241 × 77 entries).

Columns:

- `farm`: row number of the farm in Dataset S1.
- `infection_day`: day of the letter B (days run from 1 to 77; the source gives no calendar date for day 1). The authors set this day six days before mortality rose on the farm; it is not an observed date.
- `first_infectious_day`: first day with letter I.
- `cull_day`: first day with letter R; empty for farm 238, which has no R in the source.
- `infectious_days_in_file`: number of days with letter I.
- `infection_day_imputed`: True for farm 2 only, already infectious on day 1; its infection day is set to -1 from the B, E, I pattern of the file.
- `not_removed_by_day_77`, `stray_E_inside_infectious_run`: flags for the two irregular farms (238 for both).
- `days_infection_to_cull`: `cull_day` minus `infection_day` (computed here).
- `period`: whether the farm was infected before or from the first cull day (day 16) on.

## Foot-and-mouth disease, Durham area, 2001

Data S4 of Morelli et al. (2012) gives, for 15 premises of the Durham cluster of the 2001 epidemic, the location and the timing of detection and culling.

Columns from the source: `premise`, `latitude`, `longitude`, `day_detected`, `day_culled`, `lesion_age_days` (age of the oldest lesion at detection, in days).

Columns computed here:

- `date_detected_derived`, `date_culled_derived`: calendar dates, with 19 February 2001 as day 0 of the source's day scale.
- `day_infection_est`: `day_detected` minus `lesion_age_days` minus five days of incubation, the dating rule of Cottam et al. (2008).
- `days_infection_to_cull`: `day_culled` minus `day_infection_est`.

## Limitations

- Infection dates are never observed: both tables derive them from a dating rule with a fixed component (six days before increased mortality; lesion age plus five days of incubation). The spread of the delay from infection to removal is therefore understated.
- The 15 Durham premises are a local cluster within the 2001 epidemic, not the whole epidemic.

## References

Each table remains under the licence of its source. Please cite the original publications.

- Boender, G. J., T. J. Hagenaars, A. Bouma, G. Nodelijk, A. R. W. Elbers, M. C. M. de Jong and M. van Boven (2007), Risk maps for the spread of highly pathogenic avian influenza in poultry, PLoS Computational Biology, 3, e71. https://doi.org/10.1371/journal.pcbi.0030071. © 2007 Boender et al., Creative Commons Attribution licence.
- Morelli, M. J., G. Thébaud, J. Chadœuf, D. P. King, D. T. Haydon and S. Soubeyrand (2012), A Bayesian inference framework to reconstruct transmission trees using epidemiological and genetic data, PLoS Computational Biology, 8, e1002768. https://doi.org/10.1371/journal.pcbi.1002768. © 2012 Morelli et al., CC BY 4.0, https://creativecommons.org/licenses/by/4.0/.
- Cottam, E. M., G. Thébaud, J. Wadsworth, J. Gloster, L. Mansley, D. J. Paton, D. P. King and D. T. Haydon (2008), Integrating genetic and epidemiological data to determine transmission pathways of foot-and-mouth disease virus, Proceedings of the Royal Society B: Biological Sciences, 275, 887-895. https://doi.org/10.1098/rspb.2007.1442. Cited for its dating rule; none of its content is reproduced here.
