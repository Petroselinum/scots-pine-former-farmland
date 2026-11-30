# Afforestation or natural succession? Growing stock and mortality of Scots pine stands on former farmland

R code for the statistical analyses in the article by Stanisław Zięba, Piotr Budniak, Jan Banaś and Leszek Bujoczek (submitted to *Forestry: An International Journal of Forest Research*).

The study compares managed stands dominated by Scots pine (*Pinus sylvestris* L.) on 12,024 sample plots of the fourth cycle (2020–2024) of the Polish National Forest Inventory (NFI), 11,388 of which were also measured in the third cycle (2015–2019). Plots in national parks and nature reserves are excluded, because forest management there is excluded or restricted. There are four types of stand origin:

| Code | Stand origin |
|---|---|
| A | Afforestation of post-agricultural land |
| NS | Natural succession on post-agricultural land |
| AR | Artificial regeneration on land with continuous forest cover |
| NR | Natural regeneration on land with continuous forest cover |

## Contents

- `pine_stand_origin_analysis.ipynb` is a Jupyter notebook (R kernel) with the code and results of all analyses, executed on the full data set. It reproduces Tables 1–3, Figures 2–6, Supplementary Figures S1–S3 and Supplementary Tables S1–S31 of the article. Figure 1 is a map prepared in GIS software and is not produced by the notebook.
- With `save_outputs <- TRUE`, the figures are saved under the numbers used in the article: `figure_2a.png`, `figure_2b.png` and `figure_3.png` to `figure_6.png` (Figs 2–6), and `figure_S1.png` to `figure_S3.png` (Supplementary Figs S1–S3).
- An earlier version of the code, prepared for a submission to *Forest Ecology and Management*, is archived in Zenodo (https://doi.org/10.5281/zenodo.24203472). Compared with that version, the present notebook excludes plots in national parks and nature reserves; adds Section 7 (remeasured plots in NFI cycles III and IV: change in growing stock volume compared with the chronosequence, 5-year volume balance adjusted for site fertility group, and the harvest-to-increment ratio with its test; Fig. 3, Tables S23–S28) and Section 8 (forest ownership and management history: sensitivity analyses and causes of stand damage; Tables S29–S31); and uses the table and figure numbers of the Forestry article. The Shannon index (also as a predictor in the growing stock volume model) and the multivariate analyses of species composition (PCA, envfit, RDA and PERMDISP) were removed.

## Data

The NFI data analysed in the study are not the property of the authors, and the authors do not have permission to share them. The data are therefore not included in this repository. The notebook shows only aggregated results and the first five rows of each input table, with sequential numbers instead of plot and cluster identifiers.

The notebook reads eight CSV files from the `data/` folder. Their structure is described in Section 1.1 of the notebook:

| File | One row per |
|---|---|
| `plots.csv` | plot (stands up to 120 years old) |
| `site_types.csv` | plot |
| `species_groups.csv` | plot × species group |
| `tree_counts.csv` | plot |
| `standing_dead_trees.csv` | plot |
| `remeasurement.csv` | plot (ownership, recorded treatments, 5-year volume balance between cycles III and IV) |
| `management_records.csv` | plot (tending condition, cause of stand damage, stumps, trees that died between the cycles) |
| `all_stands_cycle4.csv` | plot (all stands up to 100 years old regardless of species; Table S28) |

## Requirements

- R 4.3.1 with Jupyter and the IRkernel.
- Packages, with the versions used for the published results: mgcv 1.9-0, gamm4 0.2-6, lme4 2.0-6, nlme 3.1-163, emmeans 1.10.0, MASS 7.3-60, sandwich 3.1-0, lmtest 0.9-40, car 3.1-2, multcomp 1.4-25, ggplot2 4.0.3, ragg 1.2.6, dplyr 1.1.3, tidyr 1.3.0, readr 2.1.4 and jsonlite.
- The figures use the Liberation Sans font.

Section 9 of the notebook lists the versions found at run time.

## Running the notebook

1. Put the input files in `data/`.
2. Execute the notebook, for example:

   ```bash
   OPENBLAS_NUM_THREADS=1 jupyter nbconvert --to notebook --execute pine_stand_origin_analysis.ipynb
   ```

   A full run takes about 3 minutes.

With `save_outputs <- TRUE` (the default), figures (PNG, 300 dpi) and tables (CSV and JSON) are also written to `output/`. The cluster bootstraps use a fixed random seed (`set.seed(2026)`), so repeated runs give the same results.

The R code was written with the assistance of the generative AI model Claude Opus 5.5 (Anthropic) and was reviewed by the authors (‘Software’ in the article).

## Citation

If you use this code, please cite the article and the archived version of the code:

- Zięba, S., Budniak, P., Banaś, J., Bujoczek, L. Afforestation or natural succession? Growing stock and mortality of Scots pine stands on former farmland. Submitted to *Forestry: An International Journal of Forest Research*.
- Code: Zenodo, https://doi.org/10.5281/zenodo.[DOI of this release].

## License

CC BY 4.0, as stated in the Zenodo record.
