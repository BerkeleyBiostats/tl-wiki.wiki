# Existing Packages
* [SuperLearner](https://github.com/ecpolley/SuperLearner)
* [gridisl](https://github.com/osofr/gridisl)
* [origami](https://github.com/jeremyrcoyle/origami)
* [onlinesl](https://github.com/benkeser/onlinesl)
* [subsemble](https://github.com/ledell/subsemble)
* [casecontrolSL](https://www.stat.berkeley.edu/~ledell/R/casecontrolSL.pdf)
* [growthCurveSL](https://github.com/osofr/growthcurveSL)
* [OnlineSuperLearner](https://github.com/frbl/OnlineSuperLearner)

# Planned Features

## Minimum Features
* Custom Super Learner algorithms by passing a fold specific function to the main Super Learner function
* Split Specific Super Learner
  * support for split average instead of refit
* Parallelize across folds (and maybe learners?)
* Screening algorithms
* obsWeights and ids
* casecontrolSL
* Support for forced stratification/interaction terms to pick up effect modification.
* Add new learners to already fit library

## Nice-to-haves
* Rewrite glm learners to minimize memory footprint (extract and save coefficients, discard everything else from glm fit, as implemented here: https://github.com/osofr/stremr/blob/master/R/SDR_updaters.R#L41-L78 and here: https://github.com/osofr/gridisl/blob/master/R/ModelGLMsClass.R#L11-L138)
* Rewrite learners to minimize memory footprint for other commonly used algorithms
* Arbitrary fold schemes
  * create fold structure from fold indicator data column
* Use fast internal CV where supported (e.g. `h2o` and `xgboost`)
* Multinomial+Multivariate SL
* Super Learner for general (non regression) model selection problems (e.g. density estimation)

# Design

## Data structure

### Data object
Either a custom data object, like is used in [gridisl](https://github.com/osofr/gridisl/blob/master/R/DataStorageClass.R), or a data.table. Ideally, Super Learner fit object should reference this data object where necessary instead of creating a copy of it, as many learners currently do.

### Function Arguments

**Current SL arguments**
*  **Y**
    *  Current: The outcome in the training data set. Must be a numeric vector.
    *  New: **Deprecated**. Prefer `data` object and specification of which column is the outcome. If specified, a data.table is constructed using this and other arguments.
*  **X**
    *  Current: The predictor variables in the training data set, usually a data.frame.
    *  New:  **Deprecated**. Prefer `data` object and specification of which columns are the covariates. If specified, a data.table is constructed using this and other arguments.
*  **newX**
    *  Current: The predictor variables in the validation data set. The structure should match X. If missing, uses X for newX.
    *  New: Unchanged
*  **SL.library**
    *  Current: Either a character vector of prediction algorithms or a list containing character vectors. See details below for examples on the structure. A list of functions included in the SuperLearner package can be found with `listWrappers()`.
    *  New: Unchanged
*  **verbose**
    *  Current: logical; TRUE for printing progress during the computation (helpful for debugging).
    *  New: Unchanged
*  **family**
    *  Current: Currently allows `gaussian` or `binomial` to describe the error distribution. Link function information will be ignored and should be contained in the method argument below.
    *  New: **Deprecated**. `fitType` now preferred way of specifying classification or regression. If used, `gaussian` implies `fitType='regression` and `binomial` implies `fit_type=classification`.
*  **method**
    *  Current: A list (or a function to create a list) containing details on estimating the coefficients for the super learner and the model to combine the individual algorithms in the library. See `?method.template` for details.  Currently, the built in options are either "method.NNLS" (the default),     *  "method.NNLS2", "method.NNloglik", "method.CC_LS", "method.CC_nloglik", or "method.AUC".  NNLS and NNLS2 are non-negative least squares based on the Lawson-Hanson algorithm and the dual method of Goldfarb and Idnani, respectively.  NNLS and NNLS2 will work for both gaussian and binomial outcomes.  NNloglik is a non-negative binomial likelihood maximization using the BFGS quasi-Newton optimization method. NN* methods are normalized so weights sum to one. CC_LS uses Goldfarb and Idnani's quadratic programming algorithm to calculate the best convex combination of weights to minimize the squared error loss. CC_nloglik calculates the convex combination of weights that minimize the negative binomial log likelihood on the logistic scale using the sequential quadratic programming algorithm.  AUC, which only works for binary outcomes, uses the Nelder-Mead method via the optim function to minimize rank loss (equivalent to maximizing AUC).
    *  New: **Deprecated**. `lossFunction` and `metalearner` now preferred way of specifying these objects. If specified, `computePred` is used as the `metalearner` and `computeCoef` can be used in a kludgy way to get at the loss. This is of course inefficient, so we need to think about this one carefully.
*  **id**
    *  Current: Optional cluster identification variable. For the cross-validation splits, `id` forces observations in the same cluster to be in the same validation fold. `id` is passed to the prediction and screening algorithms in SL.library, but be sure to check the individual wrappers as many of them ignore the information.
    *  New:  **Deprecated**. Prefer `data` object and specification of which column contains the ids. If specified, a data.table is constructed using this and other arguments.
*  **obsWeights**
    *  Current: Optional observation weights variable. As with `id` above, `obsWeights` is passed to the prediction and screening algorithms, but many of the built in wrappers ignore (or can't use) the information. If you are using observation weights, make sure the library you specify uses the information.
    *  New:  **Deprecated**. Prefer `data` object and specification of which column contains the weights. If specified, a data.table is constructed using this and other arguments.
*  **control**
    *  Current: A list of parameters to control the estimation process. Parameters include `saveFitLibrary` and `trimLogit`. See `\link{SuperLearner.control`` for details.
    *  New: Add two new parameters, `saveSplitFits` to indicate that split specific fits should be saved and `finalRefit` to indicate whether a final refit is done on the full dataset. Error if both are `false`.
*  **cvControl**
    *  Current: A list of parameters to control the cross-validation process. Parameters include `V`, `stratifyCV`, `shuffle` and `validRows`. See `SuperLearner.CV.control` for details.
    *  New: **Deprecated**. Prefer an origami `fold` vector. If specified, attempt to create a `fold` vector from cvControl specification.
*  **env**
    *  Current: Environment containing the learner functions. Defaults to the calling environment.
    *  New: Unchanged 

**New SL arguments**
*  **data**: A data.table containing the outcome, covariates, ids, and weights. Error if both this and any of `Y`, `X`, `obsWeights`, and `id` are specified.
*  **yVar**: A character indicating which column in `data` is the outcome
*  **xVars**: A character vector indicating which columns in `data` are the covariates
*  **idVar**: A character indicating which column in `data` contains the ids
*  **weightVar**: A character indicating which column in `data` contains the weights
*  **fitType**: either `'regression'` or `'classification'`. Error if both this and `family` are specified.
*  **lossFunction**: a function taking an observed and predicted Y and returning a loss value. Should be vectorized. Possibly support for `obsWeights` although this could be included in the step of taking the mean (i.e. get the risk from the individual loss values. Error if both this and `method` are specified.
*  **metaLearner**: takes a matrix of predicted values and a coefficient vector (or whatever is needed for the combination) and generates the combined prediction Error if both this and `method` are specified.
* **folds**: An origami fold vector (each fold is a list with `training`, `validation`, and `fold_index`. Error if both this and `cvControl` are specified.
* **cvFun**: A custom function to control what is done for each CV fold. This is useful, for example, to generate Y in the case of a splitSpecific SL.
* **origamiControl**: Argument to origami to control how CV is done. This, for example, would be used to specify the details of the parallelization if desired.
* **outcomeBounds**: Restricts the outcome to be between known bounds. For now this will be done as a post-processing step on the predictions of each learner.

## Algorithm

### Screening

In `SuperLearner` screening is done as a preprocessing step for each CV-split before the library algorithms are fit. Screening algorithms return a logical vector indicating which covariates were selected. The results of these algorithms can then be combined with each learner, so that each entry in SL.library represents a combination of a screening algorithm and underlying learner. The same screening algorithm can be used for multiple learners, but it is only fit once. We'll preserve this functionality when we reimplement `SuperLearner` using origami functions.

### Grid Search

`SuperLearner` now has support for grid search over hyper-parameter space by generating a wrapper for each parameter combination. This is done using [`create.Learner`](https://github.com/ecpolley/SuperLearner/blob/master/R/create.Learner.R). This defines new learner wrappers, possibly in a self-contained environment. This is because, by default, SuperLearner pulls the learners out of the calling environment.

`gridisl` tackles grid search a bit differently. It relies on the internal cv of the `xgboost` and `h2o` libraries to select amongst hyper-parameters. We can stick with the SuperLearner approach for now.

### Default Library
We should have a default library that makes a good tradeoff between speed and a wide variety of models. We can use the library from https://github.com/ck37/atlantic-causal-2017 as a good starting point.

### Model fits

Parallelize across folds, screening algorithm, and model fits using nested foreach with `%:%` operator

### Internal CV

`gridisl` offloads the cross-validation tasks onto the individual algorithms. Several algorithms support this, and their internal cross-validation is likely faster than is possible to implement in R. If possible, we should add support for this to `SuperLearner`. Support for this will be limited to V-fold cross-validation. 

### Custom SL

Currently it's possible to modify the internal cross-validation algorithm by passing a custom `cv_fun` to `origami_SuperLearner`. This feature isn't well documented, so a vignette would help users understand how to implement this functionality for their purposes. We'll port this functionality to `SuperLearner` when we reimplement the CV routine there.

### Metalearner

The metalearner fit is currently based on `method`s as defined in the `SuperLearner` package. Ideally we'd split these into metalearner models and loss functions since these don't necessarily need to be paired.
