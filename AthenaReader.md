The class `AthenaReader` (`src/read_athena.hpp`, `src/read_athena.cpp`) is responsible for reading [Athena++ HDF5 (.athdf) files](https://github.com/PrincetonUniversity/athena-public-version/wiki/HDF5-Format). It extracts the needed data &ndash; grid structure, coordinates, and cell-centered quantities &ndash; in order to hand that data to the [`RayTracer`](https://github.com/c-white/blacklight/wiki/RayTracer).

In order to avoid dependence on an HDF5 library, `AthenaReader` parses the file from scratch, and thus is particularly long and complex. Large but obscure sections of the [200-page HDF5 standard](https://portal.hdfgroup.org/display/HDF5/File+Format+Specification) are omitted, but the code nonetheless works on all .athdf files tested. The functions provided here should provide a practical roadmap for implementing an HDF5 *writer* without use of an external library.

The only member function intended to be called externally is `Read()`.

Other than `VerifyVariables`, which checks that datasets with names appropriate for Athena++ GRMHD outputs are actually present in the file, the internal functions are largely generic tools for different components of an HDF5 file. The call structure for this class outlines the process of extracting data from an HDF5 file:

```
Read()
├→ReadHDF5Superblock()
│ └→ReadHDF5RootGroupSymbolTableEntry()
├→ReadHDF5RootHeap()
├→ReadHDF5RootObjectHeader()
│ ├→SetHDF5{Int|String}Array(...)  [multiple times]
│ │ └→ReadHDF5DataspaceDims(...)
│ └→VerifyVariables()
├→ReadHDF5Tree()
└→ReadHDF5{Float|Int}Array(...)  [multiple times]
  ├→ReadHDF5DatasetHeaderAddress(...)
  ├→ReadHDF5DataObjectHeader(...)
  └→SetHDF5{Float|Int}Array(...)
    └→ReadHDF5DataspaceDims(...)
```

Small parts of this class &ndash; those dealing with reordering bytes according to endianness &ndash; take advantage of multiple threads to run in parallel.