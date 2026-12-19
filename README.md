# CoverCrop-SoilHealth

Data and R code for "Cover crops improve soil health despite greenhouse gas trade-offs: A global meta-analysis".

The analysis uses 7,533 paired observations from 432 studies and 22 soil health indicators. It covers log response ratios (lnRR), mixed-effects models (`metafor`), subgroup analysis, a study-level correlation network and an AHP-weighted soil health index.

All analyses were performed in R version 4.5.1. The code (`SoilHealthDB_V2_CC.Rmd`) can be run by loading the required packages and reading the data file in `data/`. Figures are written to `outputs/`. Gridded covariates (SoilGrids, Global Aridity Index) are already included in the data file; download links are given in the code. The cropland map in Figure 1 (Potapov et al. 2022) is downloaded automatically on the first run. The average running time is about 5 minutes.

Contact: xpd@nwafu.edu.cn, jinshi@nwafu.edu.cn
