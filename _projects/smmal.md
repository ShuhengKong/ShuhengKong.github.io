---
layout: page
title: SMMAL
description: An R package for semi-supervised estimation of average treatment effects
importance: 1
category: software
---

**Role:** Research Assistant, University of Minnesota School of Public Health (mentor: Dr. Jue Hou), Sept. 2024 – Aug. 2026

SMMAL estimates average treatment effects (ATEs) with semi-supervised learning. It is designed for data where only some records have treatment and outcome labels, but covariates and surrogate variables are widely available. It fits outcome regressions with cross-fitting, using built-in machine learning methods or a user-supplied function, and combines labeled and unlabeled data in a doubly robust estimator.

**What I did**

- Implemented core statistical functions, optimized computational performance, and ensured compatibility with standard R workflows
- Designed and conducted simulation studies to benchmark the package against established statistical methods
- Managed the submission and revision process through publication on CRAN

**Package authors:** Jue Hou, Yuming Zhang, Shuheng Kong

**Links:** [CRAN](https://CRAN.R-project.org/package=SMMAL) · [GitHub](https://github.com/ShuhengKong/SMMAL) · [Methodology paper (Hou et al., 2021)](https://doi.org/10.48550/arXiv.2110.12336)

```r
install.packages("SMMAL")
```
