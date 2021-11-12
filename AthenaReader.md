The class `AthenaReader` (`src/athena_reader/`) is responsible for reading [Athena++ HDF5 (.athdf) files](https://github.com/PrincetonUniversity/athena-public-version/wiki/HDF5-Format). It extracts the needed data &ndash; grid structure, coordinates, and cell-centered quantities &ndash; in order to hand that data to the [`RadiationIntegrator`](https://github.com/c-white/blacklight/wiki/RadiationIntegrator).

In order to avoid dependence on an HDF5 library, `AthenaReader` parses the file from scratch, and thus is particularly long and complex. Large but obscure sections of the [200-page HDF5 standard](https://portal.hdfgroup.org/display/HDF5/File+Format+Specification) are omitted, but the code nonetheless works on all .athdf files tested. The functions provided here should provide a practical roadmap for implementing an HDF5 *writer* without use of an external library.

The only member function intended to be called externally is
- `Read`

Other than `FormatFilename`, which accounts for Blacklight's input format for file names, and `VerifyVariables`, which checks that datasets with names appropriate for Athena++ GRMHD outputs are actually present in the file, the internal functions are largely generic tools for different components of an HDF5 file. They are:

- Blacklight-specific functions (`athena_reader.cpp`):
  - `FormatFilename`
  - `VerifyVariables`
- Functions for interpreting file-level HDF5 structure (`hdf5_format_structure.cpp`):
  - `ReadHDF5Superblock`
  - `ReadHDF5RootGroupSymbolTableEntry`
  - `ReadHDF5RootHeap`
  - `ReadHDF5RootObjectHeader`
  - `ReadHDF5Tree`
  - `ReadHDF5FloatAttribute`
- Functions for reading HDF5 metadata describing arrays (`hdf5_format_metadata.cpp`):
  - `ReadHDF5DatasetHeaderAddress`
  - `ReadHDF5DataObjectHeader`
  - `ReadHDF5DataspaceDims`
- HDF5 binary data readers (`hdf5_format_arrays.cpp`):
  - `ReadHDF5IntArray`
  - `ReadHDF5FloatArray`
  - `SetHDF5StringArray`
  - `SetHDF5IntArray`
  - `SetHDF5FloatArray`

The call structure for this class outlines the process of extracting data from an HDF5 file:

```
Read()
├→ReadHDF5Superblock()
│ └→ReadHDF5RootGroupSymbolTableEntry()
├→ReadHDF5RootHeap()
├→ReadHDF5RootObjectHeader()
│ └→SetHDF5{Int|String}Array(...)  [multiple times]
│   └→ReadHDF5DataspaceDims(...)
├→ReadHDF5Tree()
├→ReadHDF5FloatAttribute()
│ └→SetHDF5FloatArray(...)
└→ReadHDF5{Int|Float}Array(...)  [multiple times]
  ├→ReadHDF5DatasetHeaderAddress(...)
  ├→ReadHDF5DataObjectHeader(...)
  └→SetHDF5{Int|Float}Array(...)
    └→ReadHDF5DataspaceDims(...)
```

Small parts of this class &ndash; those dealing with reordering bytes according to endianness &ndash; take advantage of multiple threads to run in parallel.
