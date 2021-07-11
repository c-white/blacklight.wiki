The following is a list of planned improvements to the code, in rough order of priority:

- Add nonthermal electrons.
- Add checkpoints after logically distinct tasks, to enable reuse of earlier computation:
    - Setting up and tracing geodesics.
    - Defining mapping from simulation data to rays.
    - Mapping data.
- Allow for multiple variations on parameters (frequency, unit scale, electron model) to be run together.
- Add more options for integration, and test accuracy and performance.

Further improvements that might be considered if there is need include:

- Add support for other codes' simulation data.
- Add other formulaic models of plasma.
- Extend to MPI for easily operating in batches.
- Add HDF5 outputs, especially for batch jobs.
- Add support for other compilers.