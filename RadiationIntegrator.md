The class `RadiationIntegrator` (`src/radiation_integrator/`) is responsible for much of the scientific computation in Blacklight. Its main tasks can be summarized as:
1. Remap simulation data onto rays.
2. Calculate radiative transfer coefficients (emissivities, etc.).
3. Integrate radiation and other quantities along rays.
4. Control adaptive mesh refinement. When this is active, execution alternates between `RadiationIntegrator` (integrating light and evaluating which regions need refinement) and [`GeodesicIntegrator`](https://github.com/c-white/blacklight/wiki/GeodesicIntegrator) (calculating rays in newly refined regions).

The only member function intended to be called externally is
- `Integrate`

The full list of internal functions is:
- Checkpoint saving and loading (`sample_checkpoint.cpp`):
  - `SaveSampling`
  - `LoadSampling`
- Functions for remapping data from simulation grid to ray sample points (`simulation_sampling.cpp`):
  - `ObtainGridData`
  - `CalculateSimulationSampling`
  - `SampleSimulation`
  - `FindNearbyInds`
  - `InterpolateSimple`
  - `InterpolateAdvanced`
- Synchrotron coefficient calculations (`simulation_coefficients.cpp`):
  - `CalculateSimulationCoefficients`
  - `Hypergeometric`
- Support for analytic prescriptions (`formula_coefficients.cpp`):
  - `CalculateFormulaCoefficients`
- Unpolarized transport (`unpolarized.cpp`):
  - `IntegrateUnpolarizedRadiation`
- Polarized transport (`polarized.cpp`):
  - `IntegratePolarizedRadiation`
- False-color rendering along rays (`rendering.cpp`):
  - `Render`
- Adaptive ray tracing (`radiation_adaptive.cpp`):
  - `CheckAdaptiveRefinement`
  - `EvaluateBlock`
- Auxiliary functions for evaluating geometric quantities (`radiation_geometry.cpp`):
  - `RadialGeodesicCoordinate`
  - `ConvertFromCKS`
  - `CoordinateJacobian`
  - `CovariantGeodesicMetric`
  - `ContravariantGeodesicMetric`
  - `GeodesicConnection`
  - `CovariantSimulationMetric`
  - `ContravariantSimulationMetric`
  - `Tetrad`

Much of the computation in this class is parallelized over threads.
