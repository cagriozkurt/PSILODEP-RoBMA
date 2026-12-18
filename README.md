# Publication bias in psilocybin depression trials: a RoBMA re-analysis

[![Status](https://img.shields.io/badge/status-under%20review-orange)]() [![R](https://img.shields.io/badge/R-4.6.1-blue)](https://cran.r-project.org/) [![RoBMA](https://img.shields.io/badge/RoBMA-5.0.0-blue)](https://cran.r-project.org/package=RoBMA) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

This repository contains the full reproducibility code for an independent Robust Bayesian Meta-Analysis (RoBMA) re-analysis of Singleton et al. (2026) (*Journal of Psychopharmacology*, under revision).

**Target paper:** 

> Singleton SP, Sevchik BL, Lahey A, Cuijpers P, Harrer M, Jones MT, Nayak SM, Strain EC, Vandekar SN, Dworkin RH, Scott JC, & Satterthwaite TD. A living systematic review, meta-analysis and open-data resource of randomized controlled trials of psilocybin treatment for symptoms of depression. *Nature Mental Health* 4, 870–880 (2026). <https://doi.org/10.1038/s44220-026-00630-8>

**Open dataset:** Singleton SP, Sevchik BL, Lahey A *et al.* `metapsy-project/data-depression-psiloctr`, Version 25.1.2 — pinned to the exact version cited in the published paper's own reference list. Zenodo (2025). <https://doi.org/10.5281/zenodo.17657950>

------------------------------------------------------------------------

## What we did

Singleton et al. assessed publication bias using Egger's test on their primary (12-study) model (intercept = −1.58, t = −1.34, p = 0.21, non-significant) — a method with low power at this sample size that provides no bias-corrected effect estimate. We applied **Robust Bayesian Meta-Analysis** (RoBMA; Maier, Bartoš & Wagenmakers, 2022) to the same open dataset and the same primary model (all 12 studies).

RoBMA (v5.0.0) fits a default ensemble of 36 models (`2 × 2 × 9`) simultaneously varying effect presence ($\mu \sim \text{Normal}(0, 0.707)$ for SMD; $\text{Normal}(0, 1)$ for log-RR), heterogeneity ($\tau \sim \text{Normal}^+(0, 0.354)$ for SMD; $\text{Normal}^+(0, 0.5)$ for log-RR), and publication bias (no bias vs. 6 Vevea–Hedges step-weight functions plus directional PET and PEESE), delivering Bayes Factors for each component and a model-averaged, bias-corrected posterior.

------------------------------------------------------------------------

## Key results

| Analysis | k | Published g | RoBMA μ [95% CrI] | BF_pb |
|---------------|---------------|---------------|---------------|---------------|
| Primary (single-level) | 12 | 0.90 [0.55, 1.26] | 0.54 [0.00, 0.99] | **3.93** |
| Excl. open-label | 9 | 0.81 [0.60, 1.03] | 0.77 [0.19, 0.98] | 0.73 |
| Multilevel (all timepoints) | 37 (12 clusters) | 0.82 [0.57, 1.08]† | 0.00 [−0.16, 0.78] | **25.59** |

†CHE model estimate (Singleton et al.); multilevel result is exploratory.

**Primary finding:** Moderate evidence for publication bias (BF_pb = 3.93; posterior probability = 0.80), driven primarily by PET-PEESE small-study models (combined posterior probability = 0.71 vs. 0.09 across step-weight functions). The bias-corrected pooled effect (g ≈ 0.54) is 40% smaller than the published value, with a credible interval spanning to zero. Excluding open-label studies (BF_pb = 0.73, weak evidence against bias) or the Davis (2021) outlier (BF_pb = 0.86) removes the bias signal.

------------------------------------------------------------------------

## Repository structure

```         
sypres/
├── psilodep-robma.Rmd             # Main analysis — set run_fresh = TRUE/FALSE here
├── extract_sample_sizes.R         # Pulls per-study arm N (Supplementary Table 1)
├── sample_sizes_primary.csv       # Output of extract_sample_sizes.R
├── psilodep-robma-results.RData   # Pre-computed RoBMA models
├── .gitignore
└── README.md
```

------------------------------------------------------------------------

## Reproducing the analysis

### Quick start (pre-computed models, \~2 min to knit)

1.  Clone the repository
2.  Open `psilodep-robma.Rmd` — confirm `run_fresh <- FALSE` at the top
3.  Knit the document

### Full rerun from scratch (\~2 min on Apple Silicon with RoBMA 5.0 / JAGS 5)

Set `run_fresh <- TRUE` in `psilodep-robma.Rmd`. This fits all 17 RoBMA models (primary, 5 subgroups, 5 sensitivities, 3 additional two-sided prior-sensitivity fits, response, remission, multilevel) and saves `psilodep-robma-results.RData`.

------------------------------------------------------------------------

## System requirements

| Requirement | Version tested | Notes |
|------------------------|------------------------|------------------------|
| R | 4.6.1 |  |
| JAGS | 5.0.2 | Required by RoBMA 5.0.0 (`rjags >= 5-5`). Install from <https://mcmc-jags.sourceforge.io/> or Homebrew |
| RoBMA | 5.0.0 | On Apple Silicon (M-series), install from source — see below |
| BayesTools | 0.5.0 | Required by RoBMA 5.0.0 |
| metapsyData | 0.3.0 | Provides the open dataset |
| metapsyTools | 1.0.14 | Data filtering and frequentist meta-analysis utilities |
| tidyverse, scales | current CRAN | Includes `ggplot2`, `dplyr`, `purrr`, `stringr` |
| dmetar | 0.1.0 | Egger's test comparator |
| magick | 2.9.1 | Requires ImageMagick system library |
| pdftools | 3.9.0 | Required by `magick::image_read_pdf` |
| rmarkdown, knitr | current CRAN | Document knitting |

### Apple Silicon note

On Apple Silicon, install JAGS 5 via Homebrew and build `rjags`, `BayesTools`, and `RoBMA` from source using `pkg-config` and the version-independent Homebrew GCC symlink:

``` r
# 1. Install JAGS 5
system("brew install jags")

# 2. Add to ~/.R/Makevars (adjust GCC major version if needed)
# FLIBS=-L/opt/homebrew/opt/gcc/lib/gcc/current/gcc/aarch64-apple-darwin25/16
#   -lemutls_w -lheapt_w -L/opt/homebrew/opt/gcc/lib/gcc/current -lgfortran

# 3. Install from source
Sys.setenv(PKG_CONFIG_PATH = "/opt/homebrew/opt/jags/lib/pkgconfig")
install.packages(c("rjags", "BayesTools", "RoBMA"), type = "source")
```

------------------------------------------------------------------------

## Seed & MCMC Convergence

All 17 MCMC models use `seed = 4821`, `chains = 4`, `adapt = 2000`, `burnin = 6000`, `sample = 20000` (with `adapt = 3000`, `burnin = 8000`, `sample = 30000` for the multilevel extension). All 17 models achieved $\hat{R} \le 1.008$ and $\text{ESS}_\mu \ge 1{,}167$ (single-level primary $\text{ESS}_\mu = 23{,}284$, $\hat{R} = 1.000$), with visual traceplot inspection confirming balanced mixing across the product space. Results may differ slightly across platforms due to JAGS compiler differences; all substantive conclusions are robust.

------------------------------------------------------------------------

## Citation

If you use this code, please cite:

> Çağrı Özkurt. Publication bias in randomized trials of psilocybin for depression: a Robust Bayesian Meta-Analysis. *Journal of Psychopharmacology* (under revision, 2026). [DOI to be added]

And the methods paper:

> Maier M, Bartoš F & Wagenmakers E-J. Robust Bayesian meta-analysis: addressing publication bias with model-averaging. *Psychological Methods* 28(1), 107–122 (2023). <https://doi.org/10.1037/met0000405>

For the multilevel extension:

> Bartoš F, Maier M & Wagenmakers E-J. Robust Bayesian multilevel meta-analysis: adjusting for publication bias in the presence of dependent effect sizes. *Behavior Research Methods* (2026). <https://doi.org/10.3758/s13428-026-03023-y>

------------------------------------------------------------------------

## License

MIT — see [LICENSE](LICENSE). The analysis code is freely reusable.

------------------------------------------------------------------------
