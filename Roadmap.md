# Roadmap to v0.1

Goal: prepare version to be submitted to CRAN.

## Features

### Specify

- General
    - [ ] Validate user-given fixed values for parameters.
    - [ ] Force minimum bounds in parameter space.
    - [ ] Allow ordered constraint in multivariate parameters.
    - [ ] Add `check_structure` to validate the structure of the Specification object.
    - [ ] Add `explain` to pretty print information about the model specification.
- Hidden Markov Models
    - [ ] Allow fixed values for initial and transition probabilities.
- Mixture models
    - [ ] Add assignment probabilities for mixture.

### Validate

- [ ] Add `recover` to reproduce a run.
- [ ] Add print, plots and other convenience functions to analyze the results.

### Fit

- [ ] Pretty output for print, summary, show, and other related descriptive functions.
- [x] Simplify simulated sample extraction.
- [x] Validate user-given covariates against model specification (ex. dimension of observation series).

### Diagnose

- [ ] Add extractors for quantities computed in posterior predictive checks.

### Visualize

- [ ] Add histograms (multiple plots and overlay) of observation by estimated cluster.

### Select

- [ ] Add support for information criterion.

## Software & Documentation
- [ ] Improve naming convention for user-facing functions (name, arguments, and internal variables).
- [ ] Add unit tests for all functions.
- [ ] Document all functions with Roxygen.
- [ ] Write vignette.
- [ ] Create an example about a mixture model with multivariate density.

## Bugs
- [ ] `parse_initial` and `parse_transition` unnecessarily call prior on link densities.
- [ ] `write_model` produces code with misalignment problems and unnecessary white spaces.
- [ ] Resolve naming convention for `alpha` (currently a name for some density parameter and the forward quantity).
- [ ] Register all MCMC-only functions to the `stanfit` object.

# v0.2

Goal: expand model support and tools for data analysis.

## Features

### Specify

- General
    - [ ] Add densities: [TO BE COMPLETED].
    - [ ] Use column names of user-input observation for pretty print and plots.
- Observation model
    - [ ] Add ARMA and GARCH observation model.
- Transition model
    - [ ] Add logistic transition model for K = 2.
    - [ ] Add multinomial regression with baseline reference category for transition model.

### Validate

- [ ] Provide predictive checks specific for mixture and time-varying models.

### Fit

- [ ] Allow user to minimize output by Stan compiler and optimizer. Keep output, show only if error.

### Diagnose
- [ ] Add support for pseudo-residuals.

### Visualize
- [ ] Allow drawing a multivariate series in one plot.
- [ ] Add visualizations for covariates.
- [ ] Add visualizations specific for mixture and time-varying models.
- [ ] Add scatterplot for multivariate (possibly clustered) observations.

### Select

None.

## Software & Documentation

- [ ] Five applications from different fields.

# Roadmap to v0.1

Goal: prepare version to be submitted to JSS.

[TO BE COMPLETED]