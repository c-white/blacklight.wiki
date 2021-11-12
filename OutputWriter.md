The class `OutputWriter` (`src/output_writer/`) is responsible for dumping the ray-tracing results to a file. The output file may be one of:
- A .npz dump supporting multiple arrays and metadata. This is the recommended choice, and it supports all features of Blacklight.
- A .npy dump of a single array with no metadata. This supports polarization, but not multiple frequencies, auxiliary images, renderings, or adaptive ray tracing.
- A raw binary dump of a single array with no metadata. This is more restrictive than the .npy, as it does not support polarization.

Those interested in file formats might be interested to learn that an .npy file is essentially a raw data dump prepended with an ASCII header interpretable as Python dict literal describing the array. At the same time, an .npz file is nothing more or less than a ZIP file containing .npy files as records. ZIP is not complicated structurally, but it does require including a specific CRC-32 check value, and most ZIP readers (including NumPy's) will refuse to read data that does not match the check value. Blacklight does not currently write ZIP64 files, so very large outputs might not work.

The only member function intended to be called externally is
- `Write`

The file format details are delegated to the remaining functions, most of which deal with NumPy and ZIP formats:
- Preparatory input parsing (`output_writer.cpp`):
  - `FormatFilename`
- Raw data writer (`raw_format.cpp`):
  - `WriteRaw`
- NumPy (.npy and .npz) data writer (`numpy_format.cpp`):
  - `WriteNpy`
  - `WriteNpz`
  - `GenerateNpyFromArray`
  - `GenerateNpyFromArray`
- ZIP formatter (`zip_format.cpp`):
  - `GenerateZIPLocalFileHeader`
  - `GenerateZIPCentralDirectoryHeader`
  - `GenerateZIPEndOfCentralDirectoryRecord`
  - `CalculateCRC32`

Outputs are written in serial by a single thread.
