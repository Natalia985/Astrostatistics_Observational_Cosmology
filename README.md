# Astrostatistics for Observational Cosmology

This repository contains code written as part of coursework for the MASS course Astroinformatics – Astrostatistics and Machine Learning in Observational Astronomy in the University of Belgrade. 

Instructor: Prof Dr. A. Kovačević

The aim of this repository is to apply statistical methods to astronomical observations, focusing on data exploration, uncertainty analysis, and cosmological parameter estimation.

### Data

The main datasets used in the exercises include:

* Pantheon+: Type Ia supernova observations used to study cosmological expansion and estimate cosmological parameters.
* SDSS-RM: Light curves of active galactic nuclei (AGN), used to explore observational cadence, variability, and data structure.

### Repository Structure

The repository is organized into laboratory notebooks covering different topics. Each notebook contains the code, explanations, figures, and results for the corresponding exercise. 

### Laboratory Exercises

**Lab 1 – Anatomy of Real Cosmological Data**

Exploration of the Pantheon+ and SDSS-RM datasets, focusing on data structure, measurement uncertainties, repeated observations, and observational biases.

**Lab 2 – Real Hubble Diagram: Residuals, Bootstrap and Statistical Evidence**

Analysis of Type Ia supernova observations using a reference cosmological model. The exercise focuses on residuals, bootstrap methods, and statistical tests to evaluate differences in the data.

**Lab 3 – Building a Cosmological Likelihood**

Estimation of the matter density parameter $\Omega_m$ using Pantheon+ supernova observations and a flat ΛCDM model. The analysis includes likelihood calculations, parameter estimation, and uncertainty analysis.

**Lab 4 – Bayesian Cosmology**

Bayesian estimation of $\Omega_m$ and $M_B$ using Pantheon+ supernova observations and a flat ΛCDM model. The analysis includes posterior distributions, credible intervals, prior sensitivity, and residual diagnostics.

**Lab 5 – MCMC, Covariance and Nuisance-Parameter Degeneracy**  

Estimation of $\Omega_m$ and MB using Pantheon+ supernova observations, comparing statistical and systematic covariance. The analysis includes MCMC validation against a grid posterior, seed sensitivity, short-chain diagnostics, and the degeneracy between MB and $H_0$.

**Lab 6 – Robustness to Real Sample Definition**

Analysis of how the inferred $\Omega_m$ and $M_B$ change under different Pantheon+ sample definitions, keeping the model and full statistical and systematic covariance treatment fixed. The exercise includes redshift cuts, an uncertainty cut, survey exclusion, and diagnostic plots to distinguish sample sensitivity from a formal selection correction.

**Lab 7 – Quasar Reverberation Mapping**

Estimation of $H_beta$ time delays for 20 SDSS-RM quasars using continuum and emission-line observations. The analysis includes ICCF lag estimation, FR/RSS uncertainty, sampling and robustness diagnostics, comparison with published results, and assessment of suitability for further cosmological study.

**Lab 8 – Supernova–Quasar Cosmology and Paper Audit**

Analysis of Pantheon+ supernova observations and a critical review of a joint SN–QSO cosmological study. The exercise includes full versus diagonal covariance fits, calibration degeneracies, residual diagnostics, and a selection experiment to distinguish reduced scatter from independent cosmological validation.
