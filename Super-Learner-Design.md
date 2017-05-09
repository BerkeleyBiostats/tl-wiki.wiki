# Existing Packages
* [SuperLearner](https://github.com/ecpolley/SuperLearner)
* [gridisl](https://github.com/osofr/gridisl)
* [origami](https://github.com/jeremyrcoyle/origami)
* [onlinesl](https://github.com/benkeser/onlinesl)
* [subsemble](https://github.com/ledell/subsemble)
* [casecontrolSL](https://www.stat.berkeley.edu/~ledell/R/casecontrolSL.pdf)
# Planned Features

## Minimum Features
* Custom Super Learner algorithms by passing a fold specific function to the main Super Learner function
* Split Specific Super Learner
  * support for split average instead of refit
* Parallelize across folds (and maybe learners?)
* Screening algorithms
* Grid parameter search
* obsWeights and ids
* casecontrolSL

## Nice-to-haves
* Rewrite glm learners to minimize memory footprint (extract and save coefficients, discard everything else from glm fit, as implemented here: https://github.com/osofr/stremr/blob/master/R/SDR_updaters.R#L41-L78 and here: https://github.com/osofr/gridisl/blob/master/R/ModelGLMsClass.R#L11-L138)
* Rewrite learners to minimize memory footprint for other commonly used algorithms
* Arbitrary fold schemes
  * create fold structure from fold indicator data column
* Use fast internal CV where supported (e.g. `h2o` and `xgboost`)
* Multinomial+Multivariate SL
* Super Learner for general (non regression) model selection problems

# Design

## Data structure

### Data object
Either a custom data object, like is used in [gridisl](https://github.com/osofr/gridisl/blob/master/R/DataStorageClass.R), or a data.table. Ideally, Super Learner fit object should reference this data object where necessary instead of creating a copy of it, as many learners currently do.

### SL specification

A named list defining a SL to run against a data object, including the following parameters:

* Folds
  * Possibly rename this to validation scheme so it's not so tied to k-fold cross-validation.
  * Might need support for more than two sets for a given "fold" (e.g. training, testing, validation). This would be helpful for things like `CV.SuperLearner`. Or arbitrary levels of nested validation/stacking.
  * Fold structure created by indicators 
* Covariates - character (or index) vector of covariate column names
* Outcomes - character (or index) indicating outcome column
  * Maybe this is split-specific for Super Learner with a nuisance parameter
* family - probability distribution of the outcome(s)
* obsWeights
* id (maybe folds handles this)
* Library
  * screening functions
  * learner functions
  * hyper-parameter grids
* Custom `cv_fun` (where appropriate)
* Combination method (meta-learner) (todo: define structure)
  * May want to support a vector of meta-learners, which can be compared via external CV (CV.SuperLearner)
* Other SL arguments (todo: list)
* decouple metalearner model and loss function, estimate parameters with arbitrary loss functions using optimize


## Algorithm

### Screening

In `SuperLearner` screening is done as a preprocessing step for each CV-split before the library algorithms are fit. Screening algorithms return a logical vector indicating which covariates were selected. The results of these algorithms can then be combined with each learner, so that each entry in SL.library represents a combination of a screening algorithm and underlying learner. The same screening algorithm can be used for multiple learners, but is only fit once. It should be easy enough to re-implement this in `origami`.

### Grid Search

`SuperLearner` now has support for grid search over hyper-parameter space by generating a wrapper for each parameter combination. This is done using [`create.Learner`](https://github.com/ecpolley/SuperLearner/blob/master/R/create.Learner.R). This defines new learner wrappers, possibly in a self-contained environment. This is because, by default, SuperLearner pulls the learners out of the calling environment.

`gridisl` tackles grid search a bit differently. It relies on the internal cv of the `xgboost` and `h2o` libraries to select amongst hyper-parameters.

It should be easy enough to reimplement the `SuperLearner` style of grid search, but ideally this would be accomplished without the need to generate multiple learner functions.

### Default Library
We should have a default library that makes a good tradeoff between speed and a wide variety of models.

### Model fits

Parallelize across folds and model fits using nested foreach with `%:%` operator

### Internal CV

`gridisl` offloads the cross-validation tasks onto the individual algorithms. Several algorithms support this, and their internal cross-validation is likely faster than is possible to implement in R. If possible, we should add support for this to `origami`. I do think this limits us to V-fold cross-validation. 

### Custom SL

Currently it's possible to modify the internal cross-validation algorithm by passing a custom `cv_fun` to `origami_SuperLearner`. This feature isn't well documented, so a vignette would help users understand how to implement this functionality for their purposes.

### Metalearner

The metalearner fit is currently based on `method`s as defined in the `SuperLearner` package. Time permitting, we can allow the user to define new methods or abstract the method code further, improving the generality of the package.
