The class `RayTracer` (`src/ray_tracer/*`) is responsible for all the scientific computation in Blacklight. As such, it contains a great many lines of code, but most of them are executed in order, starting with setting up the camera and proceeding with integrating geodesics, remapping data, and integrating the radiation itself.

The only member function intended to be called externally is `MakeImage()`. This in turn calls a straightforward sequence of functions to process the data:

1. `InitializeCamera()`: Sets positions and directions for every pixel in the image according to camera properties.
2. `InitializeGeodesics()`: Prepares for integration by transforming directions into covariant momenta.
3. `IntegrateGeodesics()`: Integrates the geodesic equation backward from the camera for each ray, logging positions and momenta at sufficiently close sample points along the way. This is done in Cartesian Kerr&ndash;Schild coordinates.
    - The differential equation itself is encoded in `GeodesicSubstep(...)`.
4. `TransformGeodesics()`: Transforms sampled positions and momenta into coordinates appropriate for the fluid model (which may be the same as those used for integration).
5. `SampleSimulationAlongGeodesics()`: Remaps (possibly mesh-refinement) data read from an Athena++ dump onto the ray sample points. The bookkeeping is complex, but this stage runs surprisingly fast unless interblock interpolation is used. This is only called for `model_type = simulation`.
    - Interblock interpolation makes use of the function `FindNearbyVals(...)`.
6. `IntegrateSimulationUnpolarizedRadiation()`: Integrates the unpolarized radiative transfer equation forward toward the camera for each ray, based on sampled values. This is only called for `model_type = simulation` and `image_polarization = false`.
7. `IntegrateSimulationPolarizedRadiation()`: Integrates the polarized radiative transfer equation forward toward the camera for each ray, based on sampled values. This is only called for `model_type = simulation` and `image_polarization = true`.
8. `IntegrateFormulaRadiation()`: Integrates the (unpolarized) radiative transfer equation forward toward the camera for each ray, assigning values to each sample point based on a formula. This is only called for `model_type = formula`.

There are also a number of auxiliary functions used for calculating geometric quantities in various coordinates as functions of position:

- `RadialGeodesicCoordinate`
- `CovariantGeodesicMetric`
- `ContravariantGeodesicMetric`
- `ContravariantGeodesicMetricDerivative`
- `CovariantCoordinateMetric`
- `ContravariantCoordinateMetric`
- `CoordinateConnection`
- `GeodesicCoordinateJacobian`
- `Tetrad`

Much of the computation in this class is parallelized over threads.