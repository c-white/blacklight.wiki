For anyone seeking to modify Blacklight, or to fully understand what it is doing, here is an overview of the structure of the code.

There are 4 primary classes (actually structs) that do all the work: [`InputReader`][InputReader], [`AthenaReader`][AthenaReader], [`RayTracer`][RayTracer], and [`OutputReader`][OutputReader]. Each class will only have one instantiation at a time, and each has only one or two functions intended to be called externally. The constructors and top-level functions are called in sequence by `main`, where the code loops over all but the first two calls in the case of multiple files being processed:

```
main(int argc, char *argv[])
├→InputReader::InputReader(const std::string input_file_)
├→InputReader::Read()
├→InputReader::AdjustFileNames(int index)
├→AthenaReader::AthenaReader(const InputReader *p_input_reader)
├→AthenaReader::Read()
├→RayTracer::RayTracer(const InputReader *p_input_reader, const AthenaReader *p_athena_reader)
├→RayTracer::MakeImage()
├→OutputWriter::OutputWriter(const InputReader *p_input_reader, const RayTracer *p_ray_tracer)
└→OutputWriter::Write()
```

[`InputReader`][InputReader] processes the input file given as the only argument to the executable.

[`AthenaReader`][AthenaReader], used only when dealing with simulation data (`model_type = simulation` in the input file), reads the necessary Athena++ data from its [HDF5 (.athdf) format](https://github.com/PrincetonUniversity/athena-public-version/wiki/HDF5-Format).

[`RayTracer`][RayTracer] does the bulk of the computation, including defining the camera, integrating geodesics, populating sample points along those geodesics with simulation or formula values, and integrating the radiative transfer equation.

[`OutputWriter`][OutputReader] simply writes the resulting array to a file, either as a binary dump or as a NumPy .npy or .npz file.

Each of the above classes is almost entirely self-contained. One class might read a large array belonging to another, in order to prevent unnecessary copying, but otherwise each operates only on internal values initialized during construction. The only other classes in the code are the simple exception and warning classes `BlacklightException` and `BlacklightWarning`, as well as a multidimensional `Array` class similar to but simpler than Athena++'s `AthenaArray`.

[InputReader]: https://github.com/c-white/blacklight/wiki/InputReader
[AthenaReader]: https://github.com/c-white/blacklight/wiki/AthenaReader
[RayTracer]: https://github.com/c-white/blacklight/wiki/RayTracer
[OutputReader]: https://github.com/c-white/blacklight/wiki/OutputReader