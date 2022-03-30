The class `InputReader` (`src/input_reader/`) is responsible for parsing the input file, assigning all quantities specified there to appropriately-typed variables. The other primary classes copy the values they need from `InputReader` during their construction.

`InputReader` will throw an exception if the input file tries to assign to an unrecognized variable. It does not need to find all possible variables in the input file; an exception will be thrown only if some part of the code tries to copy a necessary value from `InputReader` that is not specified in the input file.

The only member function intended to be called externally is
- `Read`

It is called only once.

Internal functions are all meant to assist in parsing the input file and interpreting the given strings. They are:
- Parsing utility functions (`input_reader.cpp`):
  - `RemoveableSpace`
  - `ReadBool`
  - `ReadTriple`
  - `ReadPole`
- Dedicated readers for Blacklight enums (`enum_readers.cpp`):
  - `ReadModelType`
  - `ReadOutputFormat`
  - `ReadSimulationFormat`
  - `ReadCoordinates`
  - `ReadCamera`
  - `ReadRayTerminate`
  - `ReadRayIntegrator`
  - `ReadFrequencySpacing`
  - `ReadFrequencyNormalization`
  - `ReadPlasmaModel`
- Special handling of rendering controls (`render_reader.cpp`):
  - `ReadRender`
- Special handling of adaptive controls (`adaptive_reader.cpp`):
  - `ReadAdaptive`

Inputs are read in serial by a single thread.
