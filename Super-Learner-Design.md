# Vision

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
* Parallelize across folds (and maybe learners?)
* Rewrite learners to minimize memory footprint
* Screening algorithms
* Grid parameter search


# Design

## Data structure

Either a custom data object, like is used in [stremr](https://github.com/osofr/stremr/blob/master/R/DataStorageClass.R), or a data.table. Fit object should reference data object where necessary instead of creating a copy of it, as many learners currently do.

## Algorithm
