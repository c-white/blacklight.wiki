The class `GeodesicIntegrator` (`src/geodesic_integrator/`) calculates the rays themselves. Its main tasks can be summarized as:
1. Set up the camera.
2. Integrate the geodesic equation to find the position and momentum of photons along each ray.

When adaptive mesh refinement is employed, any time [`RadiationIntegrator`](https://github.com/c-white/blacklight/wiki/RadiationIntegrator) determines additional refinement is needed, `GeodesicIntegrator` repeats these tasks with new rays as appropriate.

There are two member functions intended to be called externally:
- `Integrate` (called once at the beginning of code execution)
- `AddGeodesics` (called after regions have been refined)

The full list of internal functions is:
- Checkpoint saving and loading (`geodesic_checkpoint.cpp`):
  - `SaveGeodesics`
  - `LoadGeodesics`
- Camera definition (`camera.cpp`):
  - `InitializeCamera`
  - `AugmentCamera`
  - `SetPixelPlane`
  - `SetPixelPinhole`
- Geodesic equation integration (`geodesics.cpp`):
  - `IntegrateGeodesicsDP`
  - `IntegrateGeodesicsRK4`
  - `IntegrateGeodesicsRK2`
  - `ReverseGeodesics`
  - `GeodesicSubstepWithDistance`
  - `GeodesicSubstepWithoutDistance`
- Auxiliary functions for evaluating geometric quantities (`geodesic_geometry.cpp`):
  - `RadialGeodesicCoordinate`
  - `CovariantGeodesicMetric`
  - `ContravariantGeodesicMetric`
  - `ContravariantGeodesicMetricDerivative`

Much of the computation in this class is parallelized over threads.
