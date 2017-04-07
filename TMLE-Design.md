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

As much as possible, recycle model fits that are common across parameters

## Data Structure
## Algorithm
# CV-TMLE

Should be the default