Parametric solving is currently under development, with initial linear or low dimensional PoC starting to work (4Q2019).

Next steps are:
- Consolidate Tree messages and message channels with non-parametric;
- (#467) Consolidate factor definitions with existing factor residual functions (i.e. drop "ParametricFactor" definitions);
- Calculate the covariance of each clique to ensure Gaussian belief propagation can be performed;
- Expand to manifolds and mixed manifolds;
- Integrate parametric solution alongside non-parametric solution through common API and defaults.

### Reference Issues or PRs

- https://github.com/JuliaRobotics/IncrementalInference.jl/pull/468
- https://github.com/JuliaRobotics/IncrementalInference.jl/issues/467