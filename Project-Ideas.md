1. Upgrade emcee to try differential evolution move to rescue stranded walkers
2. Remove ridge alpha. Ridge alpha makes sense less sense for us in this domain that does a machine learning problem because the parameters have physical meaning and making them artificially smaller doesn't make sense. It's hard to imagine how the ridge regression problem could not be solved through weighting and parameter selection. The only thing those things cannot do is to lower the magnitude of a parameter, but does that really matter? It's hard to do it in a systematic way (rather than just introducing fictitious data) and it's meaningless once parameter refinement starts.
3. Change fitting step API to not have to go into the `Model._dbe`. This is both a code cleanliness (separation of `Database` and `Model`) and performance (no rebuilding `Model`).
4. Wights scale by 1/variance rather than 1/std deviation?
5. [[Rework Python API]]
6. Allow for treating weights as model parameters - I don't really like this because I think it makes more sense that weights are physically motivated by the uncertainty of the measurement, _not_ a parameter
7. 