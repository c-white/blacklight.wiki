The following is a list of planned improvements to the code, in rough order of priority:

- Apply units to plotting output.
- Make use of other compilers as simple as possible.
- Add nonthermal electrons.
- Add polarized transport.
- Add checkpoints after logically distinct tasks, to enable reuse of earlier computation:
    - Setting up and tracing geodesics.
    - Defining mapping from simulation data to rays.
    - Mapping data.
- Allow for multiple variations on parameters (frequency, unit scale, electron model) to be run together.
- Add more options for integration, and test accuracy and performance.
- Add alternate formulas for emission and absorption, possibly based on new simulation variables.

Further improvements that might be considered if there is need include:

- Extend to MPI for easily operating in batches.
- Add other formulaic models of plasma.
- Add support for other codes' simulation data.
- Add HDF5 outputs, especially for batch jobs.