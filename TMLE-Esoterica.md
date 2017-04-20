A place to catalogue various practical findings related to the application of Super Learner and TMLE. Things like which sub-models (clever covariate vs weights) work best in practice.

# Convergence Criteria

Traditionally we do E(D)<1/n but this doesn't work for very small parameter values. We estimate Var(Psi)=E(D^2), so if E(D)^2 is large relative to the parameter size, we're over-estimating the variance. Maybe abs(Psi)/n is a better tolerance. I cannot see a disadvantage to this other than it being too stringent in the case of a small risk difference as we discussed.  We don't want to fluctuate in second order land because then we are adjusting the model in a possibly non-fruitful manner.    