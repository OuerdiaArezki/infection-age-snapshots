# Outbreak records used in "Detecting slower removal from infection-age snapshots in a branching epidemic model"

This repository holds the two published outbreak records summarised in Section 7.1 of the manuscript

> O. Arezki, *Detecting slower removal from infection-age snapshots in a branching epidemic model* (in preparation),

and the programs that derive the quoted summaries. Section 7.4 of the manuscript calibrates a benchmark on the H7N7 delays; its numerical experiments rest on simulated data, and no statistical test is applied to the records themselves.

## Contents

| File | Content | Source | Licence of the source |
|---|---|---|---|
| `donnees/h7n7_pays_bas_2003_elevages.csv` | Avian influenza H7N7, Netherlands, 2003: infection day and cull day of 241 farms | Boender et al. (2007), Dataset S1 | Creative Commons Attribution |
| `donnees/fmd_uk2001_durham_morelli2012_15_fermes.csv` | Foot-and-mouth disease, Durham, 2001: detection day, cull day and lesion age of 15 premises | Morelli et al. (2012), Data S4 | CC BY 4.0 |
| `programmes/donnees_reelles.py` | Rebuilds both tables and prints the summaries of Section 7.1 | | |
| `programmes/simulations_h7n7.py` | Simulates the benchmark calibrated on the H7N7 delays (Section 7.4) and prints its level and power; seeds 20261212-20261215 | | |

## Summaries quoted in the manuscript

| Quantity | Value |
|---|---|
| H7N7: farms infected from the first cull on, with a cull day | 189 |
| H7N7: mean delay from assigned infection day to cull | 9.1 days |
| H7N7: new infections from the first cull on, and culls | 190 and 240, ratio 0.79 |
| Durham: mean delay from estimated infection date to cull, 15 premises | 9.0 days |
| Coefficient of variation of the delay | 0.23 in both records |
| Calibrated benchmark (Section 7.4): estimated level | 0.100 |
| Calibrated benchmark: estimated power, conditional and common thresholds | 0.388 and 0.337 |

## Changes made to the source files

- H7N7: the daily status letters of Dataset S1 (S susceptible, B infected that day, E latent, I infectious, R removed; 77 days) were converted into one row per farm. Farm 2 is already infectious on day 1 and its infection day is set to -1. Farm 238 has no cull day in the source. The table reproduces Dataset S1 exactly; the program checks the 241 × 77 entries.
- Durham: columns were renamed, and calendar dates (day 0 = 19 February 2001), the estimated infection day and the delay from infection to cull were added.

## Conventions

- H7N7: the infection day is set by the authors of the source, six days before mortality rose on the farm. The source gives no calendar date for day 1.
- Durham: the infection day is the detection day minus the age of the oldest lesion minus five days of incubation, the dating rule of Cottam et al. (2008).
- Both rules add a fixed duration, so the spread of the delay is understated.

## Reproducing the tables and the summaries

```
python programmes/donnees_reelles.py
python programmes/simulations_h7n7.py
```

Python 3.9 or later with numpy and pandas.

## Sources

Each record remains under the licence of its source. Please cite the original publications.

- Boender, G. J., T. J. Hagenaars, A. Bouma, G. Nodelijk, A. R. W. Elbers, M. C. M. de Jong and M. van Boven (2007), Risk maps for the spread of highly pathogenic avian influenza in poultry, PLoS Computational Biology, 3, e71. https://doi.org/10.1371/journal.pcbi.0030071. © 2007 Boender et al., Creative Commons Attribution licence.
- Morelli, M. J., G. Thébaud, J. Chadœuf, D. P. King, D. T. Haydon and S. Soubeyrand (2012), A Bayesian inference framework to reconstruct transmission trees using epidemiological and genetic data, PLoS Computational Biology, 8, e1002768. https://doi.org/10.1371/journal.pcbi.1002768. © 2012 Morelli et al., CC BY 4.0, https://creativecommons.org/licenses/by/4.0/.

Cited for its dating rule, without reproduction of its content:

- Cottam, E. M., G. Thébaud, J. Wadsworth, J. Gloster, L. Mansley, D. J. Paton, D. P. King and D. T. Haydon (2008), Integrating genetic and epidemiological data to determine transmission pathways of foot-and-mouth disease virus, Proceedings of the Royal Society B: Biological Sciences, 275, 887-895. https://doi.org/10.1098/rspb.2007.1442. © 2008 The Royal Society.
