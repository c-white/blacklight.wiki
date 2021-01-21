For anyone seeking to modify Blacklight, or to fully understand what it is doing, here is an overview of the structure of the code.

There are 4 primary classes (actually structs) that do all the work: [[InputReader]], [[AthenaReader]], [[RayTracer]], [[OutputReader]]. Each class is only instantiated once, and each has only one function intended to be called externally. The 4 constructors and 4 top-level functions are called in sequence by `main`:

```
main()
├→InputReader::InputReader()
├→InputReader::Read()
├→AthenaReader::AthenaReader()
├→AthenaReader::Read()
├→RayTracer::RayTracer()
├→RayTracer::MakeImage()
├→OutputWriter::OutputWriter()
└→OutputWriter::Write()
```

[[InputReader]] processes the input file given as the only argument to the executable.

[[AthenaReader]], used only when dealing with simulation data (`model_type = simulation` in the input file), reads the necessary Athena++ data from its [HDF5 (.athdf) format](https://github.com/PrincetonUniversity/athena/wiki/HDF5-Format).

[[RayTracer]] does the bulk of the computation, including defining the camera, integrating geodesics, populating sample points along those geodesics with simulation or formula values, and integrating the radiative transfer equation.

[[OutputWriter]] simply writes the resulting array to a file, either as a binary dump or as a NumPy .npy file.

Each of the above classes is almost entirely self-contained. One class might read a large array belonging to another, in order to prevent unnecessary copying, but otherwise each operates only on internal values initialized during construction. The only other classes in the code are the simple exception and warning classes `BlacklightException` and `BlacklightWarning`, as well as a multidimensional `Array` class similar to but simpler than Athena++'s `AthenaArray`.