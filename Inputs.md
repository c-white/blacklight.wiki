Blacklight takes a single command-line argument specifying an input file, which in turn contains everything the code needs to run.

Input files are simple text files with `<variable> = <value>` syntax, one entry per line. Comments (`#`) are ignored, as are blank lines and extra spaces. The entries are grouped in the provided examples, but the ordering does not matter. Input files need not have any particular name or extension.

Specifying a variable the code does not recognize results in an error. Variables not used by the code can be omitted; an error will occur if and only if a necessary variable is unspecified. For example, none of the `formula_*` variables are used if `model_type` is set to `simulation`, so they can be either included or omitted, and they have no effect on the computation.

Values might be arbitrary strings, strings drawn from a subset (e.g. `output_format` &isin; {`raw`, `npy`, `npz`}), integers, floating point numbers, or booleans (written exactly as `true` or `false`). All possible inputs are illustrated in the included `inputs/example.input` file. Details about specific inputs can be found in the appropriate pages:

- [[General and Output Parameters]] for `model_type`, `num_threads`, and `output_*`.
- [[Camera and Ray Tracing]] for `image_*` and `ray_*`.
- [[Formula-Based Parameters]] for `formula_*` and `fallback_*`.
- [[Simulation-Based Parameters]] for `simulation_*`, `plasma_*`, and `fallback_*`.