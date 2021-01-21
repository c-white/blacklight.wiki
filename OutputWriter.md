The class `OutputWriter` (`src/write_output.hpp`, `src/write_output.cpp`) is responsible for dumping the ray tracing results to a file. Presently this includes only a single 2D array of image values, written as a simple binary dump or else a nearly equally simple binary NumPy .npy format.

The only member function is `Write()`, intended to be called externally.

Outputs are written in serial by a single thread.