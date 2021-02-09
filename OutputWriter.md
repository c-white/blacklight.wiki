The class `OutputWriter` (`src/write_output.hpp`, `src/write_output.cpp`) is responsible for dumping the ray tracing results to a file. The file can consist of a single 2D array of image values, written as a simple binary dump; or a nearly equally simple binary NumPy .npy dump; or a more complex NumPy .npz dump.

Readers interested in file formats might be interested to learn that an .npy file is essentially a raw data dump prepended with an ASCII header interpretable as Python dict literal describing the array. At the same time, an .npz file is nothing more or less than a ZIP file containing .npy files as records. ZIP is not complicated structurally, but it does require including a specific CRC-32 check value, and most ZIP readers (including NumPy's) will refuse to read data that does not match the check value.

The only member function intended to be called externally is `Write()`.

The file format details are delegated to the remaining functions, most of which deal with NumPy's format:

```
Write()
├→WriteRaw()
├→WriteNpy()
│ └→GenerateNpyFromDoubleArray(...)
└→WriteNpz()
  ├→GenerateNpyFromDoubleArray(...)
  ├→GenerateZIPLocalFileHeader(...)
  │ └→CalculateCRC32(...)
  ├→GenerateZIPCentralDirectoryHeader(...)
  └→GenerateZIPEndOfCentralDirectoryRecord(...)
```

Outputs are written in serial by a single thread.