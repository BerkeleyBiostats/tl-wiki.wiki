# Existing Packages
* [SuperLearner](https://github.com/ecpolley/SuperLearner)
* [gridisl](https://github.com/osofr/gridisl)
* [origami](https://github.com/jeremyrcoyle/origami)
* [onlinesl](https://github.com/benkeser/onlinesl)
* [subsemble](https://github.com/ledell/subsemble)

# Planned Features

* Learners with fast internal CV (e.g. h2o and xgboost)
* Arbitrary fold schemes
  * create fold structure from fold indicator data column
* Split Specific Super Learner
  * support for split average instead of refit
* Parallelize across folds (and maybe learners?)
* Rewrite learners to minimize memory footprint
* Screening algorithms
* Grid parameter search
* Custom Super Learner algorithms by passing a fold specific function to the main Super Learner function

# Design

* Parallelize model fits where possible.
* Minimize redundant data storage and object copying, by overhauling learners.
* Don't store split fits by default. 

## Data structure

Either a custom data object, like is used in [stremr](https://github.com/osofr/stremr/blob/master/R/DataStorageClass.R), or a data.table. Fit object should reference data object where necessary instead of creating a copy of it, as many learners currently do.

### Fold object

Possibly rename this to CV-scheme so it's not so tied to k-fold cross-validation. Might need support for more than two sets for a given "fold" (e.g. training, testing, validation). 

## Algorithm

### Screening

In `SuperLearner` screening is done as a preprocessing step for each CV-split before the library algorithms are fit. Screening algorithms return a logical vector indicating which covariates were selected. The results of these algorithms can then be combined with each learner, so that each entry in SL.library represents a combination of a screening algorithm and underlying learner. It should be easy enough to reimplement this in origami.

### Grid Search

`SuperLearner` now has support for grid search over hyperparameter space by generating a wrapper for each parameter combination.

### Internal CV

`stremr` offloads the cross-validation tasks onto the individual algorithms. Several algorithms support this, and their internal cross-validation is likely faster than is possible to implement in R. Therefore, if possible it might be good to add support for these algorithms. However, this adds complexity because 

### Custom SL

Currently it's possible to modify the internal cross-validation algorithm by passing a custom `cv_fun` to `origami_SuperLearner`. This feature isn't well documented, so a vignette would help users understand how to implement this functionality for their purposes.

The combination fit is based on `method`s as defined in the `SuperLearner` package. Further abstraction here might improve the generality of the package.
