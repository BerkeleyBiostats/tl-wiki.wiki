# Existing Packages

* [tmle](https://github.com/cran/tmle)
* [ltmle](https://github.com/joshuaschwab/ltmle)
* [stremr](https://github.com/osofr/stremr)
* [tmlecte](https://github.com/lendle/tmlecte) - TMLE for conditional treatment effects

# Planned Features

## Minimum

* Ability to define new parameter estimators
  * Estimator comprised of estimation function, loss function, and sub-model
* Arbitrary estimation strategies
  * Iterative
  * recursive
  * weights vs clever covariate (these are probably just different sub-model options)
* deterministic Q and g function

## Nice-to-have

## Supported Parameters

* Total causal effects (longitudinal and point exposure)
* Mediation effects (longitudinal and point exposure)
  * NDE
  * NIE
* Stochastic interventions (longitudinal and point)
* Variable Importance 
* Optimal Treatment Effects 
  * resource constrained
  * Optimal Rule
  * Value under optimal rule (CV-TMLE)
* MSMs 
* Continuous exposure

# Design

As much as possible, recycle model fits that are common across parameters. Borrow code for stremr for recursive model fits.

## Data Structure

A `parameter` specification object, containing all the details about how a parameter should be fit including:
* Functions that can be applied to the `tmledata` object described below which specify
  * A parameter definition
  * Clever covariate(s)
  * Influence curve
* A sub-model and loss function
* a treatment rule or stochastic treatment distribution (functions of the covariates, where appropriate)

A `tmledata` object containing:
* the observed data
* initial estimates (where appropriate) for 
  * outcome mechanism
  * treatment mechanism
  * censoring mechanism
This will be in long format for L-TMLE.

A list of `nodes` indicating which variables are covariates, treatments, censoring, and outcome.

## Algorithm
# CV-TMLE

Should be the default

# LTMLE probs
One terrible thing in ltmle is the fact it automatically selects binomial family for the learners and therefore for continuous outcomes, the default Rpart, RandomForest, svm and glmnet get very strange results.  It probably screws up a lot of algorithms there.  Most algorithms for continous outcomes use squared error objectives I think


