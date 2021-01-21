The class `InputReader` (`src/read_input.hpp`, `src/read_input.cpp`) is responsible for parsing the input file, assigning all quantities specified there to appropriately-typed variables. The other primary classes ([`AthenaReader`](https://github.com/c-white/blacklight/wiki/AthenaReader), [`RayTracer`](https://github.com/c-white/blacklight/wiki/RayTracer), and [`OutputWriter`](https://github.com/c-white/blacklight/wiki/OutputWriter)) copy the values they need from `InputReader` during their construction.

`InputReader` will throw an exception if the input file tries to assign to an unrecognized variable. It does not need to find all possible variables in the input file; an exception will be thrown only if some part of the code tries to copy a necessary value from `InputReader` that is not specified in the input file.

The only member function intended to be called externally is `Read()`.

Internal functions are all meant to assist in parsing the input file and interpreting the given strings. They are:

- `RemoveableSpace`
- `ReadPole`
- `ReadBool`
- `ReadModelType`
- `ReadOutputFormat`
- `ReadCoordinates`
- `ReadCamera`
- `ReadFrequencyNormalization`
- `ReadRayTerminate`

Inputs are read in serial by a single thread.