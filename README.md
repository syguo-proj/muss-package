# MUSS: Variable Selection under Measurement Error

This project implements a Bayesian variable selection method for high-dimensional linear regression with noisy covariates.

## Overview

In many applications, covariates are measured with error, which can significantly degrade the performance of standard methods such as LASSO. This project develops a spike-and-slab based approach that accounts for measurement error and improves variable selection accuracy. The method assumes additive Gaussian measurement error with column-specific variance, which is known or can be estimated from external information. It is implemented via an EM-based optimization procedure. A path-following strategy over spike parameters is used to improve stability of variable selection.

For full details of the model and algorithm, see the vignette:
[Vignette](https://github.com/ShuyuG/MUSS-package/blob/master/inst/doc/Vignette.pdf)

## Quick Start
'MUSS' package can be installed by

```devtools::install_github("ShuyuG/MUSS-package")``` 

```r
# Example
library(MUSS)

# fit model
## Z: observed covariate matrix with errors in columns
## y: response
## beta_prior_type: either Guassian type or Laplacian type prior for regression coefficient `beta`
## tauList: user specified error variance in each column
fit <- MUSS(Z, y,
            beta_prior_type = "Laplacian",
            tauList = tau)

# selected variables
fit$beta_indices

# plot path of `beta` along hyperparameter of spike prior
pathPlot(fit)
```

## Manual
[Manual](https://github.com/ShuyuG/MUSS-package/blob/master/inst/doc/MUSS_1.0.0.pdf)

## Simulation Results
[Simulation Results](https://github.com/ShuyuG/MUSS-package/blob/master/inst/doc/Simulation_Results.pdf)

## Acknowledgement
Thanks [Bo Y.-C. Ning](https://bo-ning.github.io/) for contributing original idea of 'MUSS' and discussion.
