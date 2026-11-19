
## Features
1. Support 3rd generation modeling
2. Model selection for ordering partitioned model (WIP at https://github.com/bocklund/ESPEI/tree/partitioned-ordering-fitting). Note that when we test this that PyCalphad might break `Model.models["ord"]` later to fix https://github.com/pycalphad/pycalphad/issues/318
3. Support EBEF
4. Upgrade emcee to try differential evolution move to rescue stranded walkers
5. Weighting issues: 
  - Weights scale by 1/variance rather than 1/std deviation?
  - Dataset weights still enter the parameter selection fit linearly and the score squared, while MCMC divides the standard deviation by them.
  - Standard deviations and weights should be in data units (e.g. J/K-mol_atoms but they might be used in J/K-mol_formula currently).
  - Data weights for data classes that are used by mcmc are not used by parameter generation
6. Allow for treating weights as model parameters - I don't really like this because I think it makes more sense that weights are physically motivated by the uncertainty of the measurement, _not_ a parameter
7. Add a new reference state `_MIXING` for pure elements of the same phase? Currently `_FORM` is pure elements of their SER phase, `_MIX` is endmembers of same phase.

### Easy stuff
1. LaTeX repr as `FormattedParameter._repr_latex_()` 

## Usability
1. Audit logging and error messages. Example: log datasets with bad likelihoods to warning so users can fix it. See [this blog](https://blog.guilatrova.dev/how-to-log-in-python-like-a-pro/) for other ideas. Logs should be "descriptive", "contextual", and "reactive".
2. Is there interest from GTT side to have more interoperability with their Calphad Optimizer? I think they have a great workflow, especially for helping to input datasets.
3. [[Rework Python API]]

## Documentation
1. "If you don't have any existing data, but you want the parameter to be generated, you should add a fictitious dataset for that type of data so a parameter is generated. In all cases, I would suggest adding fictitious data instead of adding parameters by hand. Adding fictitious data and adding parameters by hand are the same operation, but creating the dataset makes the process systematic and explicit."
2. Migrate workshop examples to documentation 
3. Update datasets in examples with invariants and other ZPF / dataset generalizations
4. Consider some [[Potential example systems]]
5. Better document DFT-to-Calphad workflow. Some packages are popping up now, e.g. PhaseForge
6. Adopt PyCalphad AI Policy
7. Update docs to stylize PyCalphad
8. Add Citation File Format (CFF) on GitHub
9. How to bring your own Database to ESPEI, e.g. TDB with FUNCTIONs named with VV
10. Document how to add a new refinement data type with an error function
11. Documentation page: "ESPEI for PARROT users" covering that Setup file <-> phase models and Datasets <-> POP file.
12. Better document the different variants of ZPF data and how driving forces are computed. E.g. turning Brandon's 2022-05 Calphad conference talk into docs.
13. Examples for Species. Examples for DFT/atomistic G->ESPEI
14. Unify parameter generation vs. parameter selection in the code. Define generation as the whole process (generate -> fit -> select) although maybe it should be "parameterization" generally.

## Maintenance
1. Remove ridge alpha. Ridge alpha makes sense less sense for us in this domain that does a machine learning problem because the parameters have physical meaning and making them artificially smaller doesn't make sense. It's hard to imagine how the ridge regression problem could not be solved through weighting and parameter selection. The only thing those things cannot do is to lower the magnitude of a parameter, but does that really matter? It's hard to do it in a systematic way (rather than just introducing fictitious data) and it's meaningless once parameter refinement starts.
2. Change fitting step API to not have to go into the `Model._dbe`. This is both a code cleanliness (separation of `Database` and `Model`) and performance (no rebuilding `Model`).
3. All test should test residuals instead of probabilities
4. Drop use of deprecated `Model.shift_reference_state`
5. Make desk optional (`optional-dask` vs. `make-dask-distributed-optional-with-pluggable-parallelization` branches) - the goal of this was to support being able to ship wasm for demos on try.pycalphad.org and to simplify dependencies if we don't need parallelization
6. activity residual builds new Workspace for every sample, expensive and unnecessary
7. may be a potential bug if the database's sublattice model is not as general as a datasets's sublattice model. Needs a test (both parameterization and refinement to verify)
