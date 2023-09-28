The class `SimulationReader` (`src/simulation_reader/`) is responsible for reading [Athena++ (.athdf)](https://github.com/PrincetonUniversity/athena-public-version/wiki/HDF5-Format) HDF5 files, [iharm3D](https://github.com/AFD-Illinois/docs/wiki/GRMHD-Output-Format) HDF5 files, and legacy harm3d ascii/binary files. It extracts the needed data &ndash; grid structure, coordinates, and cell-centered quantities &ndash; in order to hand that data to the [`RadiationIntegrator`](https://github.com/c-white/blacklight/wiki/RadiationIntegrator).

In order to avoid dependence on an HDF5 library, `SimulationReader` parses the file from scratch, and thus is particularly long and complex. Large but obscure sections of the [200-page HDF5 standard](https://portal.hdfgroup.org/display/HDF5/File+Format+Specification) are omitted, but the code nonetheless works on all files tested. The functions provided here should provide a practical roadmap for implementing an HDF5 *writer* without use of an external library.

The only member function intended to be called externally is
- `Read`

Other than `FormatFilename`, which accounts for Blacklight's input format for file names; `ReadAthenaK*`, which handle AthenaK's binary format; `VerifyVariables*`, which check that datasets with names appropriate for GRMHD outputs are actually present in the file; and `Convert*`, which handle coordinate systems; the internal functions are largely generic tools for different components of an HDF5 file. They are:

- Blacklight-specific functions (`athena_reader.cpp`):
  - `FormatFilename`
  - `ReadAthenaKHeader`
  - `ReadAthenaKInputs`
  - `VerifyVariablesAthena`
  - `VerifyVariablesAthenaK`
  - `VerifyVariablesHarm`
- Functions related to physical GRMHD quantities (`simulation_geometry.cpp`):
  - `ConvertCoordinates`
  - `ConvertPrimitives3`
  - `ConvertPrimitives4`
  - `GenerateSKSMap`
  - `GetSKSCoordinates`
  - `SetJacobianFactors`
- Functions for interpreting file-level HDF5 structure (`hdf5_format_structure.cpp`):
  - `ReadHDF5Superblock`
  - `ReadHDF5RootGroupSymbolTableEntry`
  - `ReadHDF5Heap`
  - `ReadHDF5RootObjectHeader`
  - `ReadHDF5FloatAttribute`
- Functions for reading HDF5 metadata describing arrays (`hdf5_format_metadata.cpp`):
  - `ReadHDF5DatasetHeaderAddress`
  - `ReadHDF5DataObjectHeader`
  - `ReadHDF5DataspaceDims`
- HDF5 binary data readers (`hdf5_format_arrays.cpp`):
  - `ReadHDF5StringArray`
  - `ReadHDF5IntArray`
  - `ReadHDF5FloatArray` (2 versions)
  - `ReadHDF5DoubleArray`
  - `SetHDF5StringArray`
  - `SetHDF5IntArray`
  - `SetHDF5FloatArray` (2 versions)
  - `SetHDF5DoubleArray`

The call structure for this class outlines the process of extracting data from an HDF5 file:

```
Read()
├→ReadHDF5Superblock()
│ └→ReadHDF5RootGroupSymbolTableEntry()
├→ReadHDF5Heap()
├→ReadHDF5RootObjectHeader()
│ └→SetHDF5{Int|String}Array(...)  [multiple times]
│   └→ReadHDF5DataspaceDims(...)
├→ReadHDF5FloatAttribute()
│ └→SetHDF5FloatArray(...)
│   └→ReadHDF5DataspaceDims(...)
└→ReadHDF5{String|Int|Float|Double}Array(...)  [multiple times]
  ├→ReadHDF5DatasetHeaderAddress(...)
  ├→ReadHDF5DataObjectHeader(...)
  └→SetHDF5{String|Int|Float|Double}Array(...)
    └→ReadHDF5DataspaceDims(...)
```

Small parts of this class &ndash; those dealing with reordering bytes according to endianness &ndash; take advantage of multiple threads to run in parallel.
