### Introduction

Several convenience scripts are included in the `scripts/` directory. These are all tested with Python&nbsp;2.7; they should be compatible or nearly compatible with Python&nbsp;3. The scripts depend only on the Python standard library and NumPy, and sometimes on Matplotlib or h5py.

Any script can be run from the command line with `-h` to show a help message. In the tables below, positional command-line arguments are indicated as `<positional_variable>`, named arguments (usually optional) are indicated as `--<named_variable>`, and abbreviations for named arguments are indicated by `-<single_letter>`.

The scripts are detailed in the sections below:
- [`generate_mock_simulation.py`](#generating-mock-simulation-data), for generating datasets to feed into Blacklight
- [`calculate_flux.py`](#calculating-flux), for reporting the total fluxes of Stokes parameters in Blacklight outputs
- [`plot_image.py`](#plotting-images), for plotting most 2D image quantities found in Blacklight outputs
- [`plot_render.py`](#plotting-renderings), for plotting false-color renderings computed by Blacklight
- [`plot_true_color.py`](#plotting-true-color-images), for making "true-color" images from multi-frequency Blacklight outputs
- [`join_outputs.py`](#joining-outputs), for selecting and merging datasets in Blacklight npz outputs

### Generating mock simulation data

The script `generate_mock_simulation.py` creates a valid [Athena++ HDF5 (.athdf)](https://github.com/PrincetonUniversity/athena/wiki/HDF5-Format), iharm3d, or harm3d output file. This is useful for exploring Blacklight's abilities without having GRMHD simulation data on hand. It can also be used to measure the effects of changing parameters in simple parameterized models of accretion flows. It is used in the [[Simulation]], [[Polarization]], [[Auxiliary Images]], [[Renderings]], [[True Colors]], and [[Adaptive Ray Tracing]] tutorials.

The required input is

| Variable   | Type   | Description                 |
| ---------- | ------ | --------------------------- |
| `filename` | string | name of file to (over)write |

Optional inputs are

| Variable                                                          | Type           | Description                                                                                                                                                               |
| ----------------------------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--format`                                                        | string         | `athdf` (default), `iharm3d`, `harm3d`, or `harm3d_ext` (not readable by Blacklight)                                                                                      |
| `--r_min`, `--r_max`                                              | floating point | range of radial coordinate to cover                                                                                                                                       |
| `--n_r`, `--n_th`, `n_ph`                                         | integer        | grid resolution in spherical coordinates                                                                                                                                  |
| `--rho_amp`, `--rho_r_power`, `--rho_th_scale`, `--rho_floor`     | floating point | amplitude, radial power-law scaling, polar exponential scaling, and minimum for <var>&rho;</var>                                                                          |
| `--pgas_amp`, `--pgas_r_power`, `--pgas_th_scale`, `--pgas_floor` | floating point | amplitude, radial power-law scaling, polar exponential scaling, and minimum for <var>p</var><sub>gas</sub>                                                                |
| `--uph_amp`, `--uph_r_power`, `--uph_th_scale`                    | floating point | amplitude, radial power-law scaling, and polar exponential scaling for <var>u</var><sup><var>&phi;</var></sup>                                                            |
| `--Bph_amp`, `--Bph_r_power`, `--Bph_th_scale`                    | floating point | amplitude, radial power-law scaling, and polar exponential scaling for <var>B</var><sup><var>&phi;</var></sup>                                                            |
| `--Bph_no_flip`                                                   | flag           | prevents <var>B</var><sup><var>&phi;</var></sup> from reversing across midplane                                                                                           |
| `--Bz_amp`, `--Bph_r_power`                                       | floating point | amplitude and radial power-law scaling for <var>B</var><sup><var>z</var></sup>                                                                                            |
| `--cutoff_r_min`, `--cutoff_r_max`                                | floating point | radial range outside of which <var>&rho;</var> and <var>p</var><sub>gas</sub> are floored and <var>u</var><sup><var>&phi;</var></sup> is zeroed                           |
| `--cutoff_th_min`                                                 | floating point | polar range (symmetric about midplane) outside of which <var>&rho;</var> and <var>p</var><sub>gas</sub> are floored and <var>u</var><sup><var>&phi;</var></sup> is zeroed |
| `--pert_amp`                                                      | floating point | amplitude of density and temperature perturbations                                                                                                                        |
| `--pert_n_r`, `--pert_n_th`                                       | floating point | numbers of perturbation wavelengths in radial and polar directions                                                                                                        |
| `--pert_n_ph`                                                     | integer        | number of perturbation wavelengths in azimuthal direction                                                                                                                 |

`harm3d_ext` is an extended version of `harm3d` containing redundant data. This legacy format is not supported by Blacklight, but may be supported by other ray-tracing codes and so is provided to facilitate comparison.

### Calculating flux

The script `calculate_flux.py` reports the total flux <var>F</var><sub><var>&nu;</var></sub>&nbsp;=&nbsp;&int;&nbsp;<var>I</var><sub><var>&nu;</var></sub>&nbsp;d<var>&Omega;</var>. If given polarized data, it will also report the corresponding polarized fluxes. It uses adaptively refined data where available. This script used in the [[Formula]], [[Simulation]], and [[Adaptive Ray Tracing]] tutorials.

The always-required inputs are

| Variable               | Type           | Description                          |
| ---------------------- | -------------- | ------------------------------------ |
| `filename_data`        | string         | name of Blacklight output to analyze |
| `--distance` (or `-d`) | floating point | distance to source in parsecs        |

Possibly-required inputs are

| Variable                    | Type           | Description                                        | Required when                  |
| --------------------------- | -------------- | -------------------------------------------------- | ------------------------------ |
| `--mass` (or `-m`)          | floating point | black hole mass in <var>M</var><sub>&#x2609;</sub> | analyzing npy or raw data      |
| `--width` (or `-w`)         | floating point | full width of image in <var>r</var><sub>g</sub>    | analyzing npy or raw data      |
| `--frequency_num` (or `-f`) | integer        | index (starting at 1) of frequency to use          | analyzing multi-frequency data |

Optional input is

| Variable                | Type    | Description                                    |
| ----------------------- | ------- | ---------------------------------------------- |
| `--max_level` (or `-l`) | integer | maximum refinement level to use in calculation |

### Plotting images

The script `plot_image.py` is used for visualizing most quantities calculated by Blacklight. This is the script to use for plotting intensity (default behavior) or anything else except [false-color renderings](#plotting-renderings) or [true-color images](#plotting-true-color-images). It uses adaptively refined data where available. This script is used in the [[Formula]], [[Simulation]], [[Advanced Formula]], [[Polarization]], [[Auxiliary Images]], and [[Adaptive Ray Tracing]] tutorials.

The always-required inputs are

| Variable        | Type   | Description                          |
| --------------- | ------ | ------------------------------------ |
| `filename_data` | string | name of Blacklight output to analyze |
| `filename_plot` | string | name of image file to (over)write    |

Possibly-required inputs are

| Variable                    | Type           | Description                                        | Required when                                                                  |
| --------------------------- | -------------- | -------------------------------------------------- | ------------------------------------------------------------------------------ |
| `--frequency_num` (or `-f`) | integer        | index (starting at 1) of frequency to use          | analyzing multi-frequency data                                                 |
| `--width` (or `-w`)         | floating point | full width of image in <var>r</var><sub>g</sub>    | analyzing npy or raw data, and axes in <var>r</var><sub>g</sub>, cm, or &mu;as |
| `--mass` (or `-m`)          | floating point | black hole mass in <var>M</var><sub>&#x2609;</sub> | analyzing npy or raw data, and axes in cm or &mu;as                            |
| `--distance` (or `-d`)      | floating point | distance to source in parsecs                      | axes in &mu;as                                                                 |

Optional inputs are

| Variable                                                               | Type                           | Description                                                                                                 |
| ---------------------------------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `--stokes_q` (or `-q`), `--stokes_u` (or `-u`), `--stokes_v` (or `-v`) | flag                           | causes plot to be of corresponding Stokes parameter                                                         |
| `--name` (or `-n`)                                                     | string                         | causes plot to be of corresponding named quantity from `filename_data`                                      |
| `--refinement_level` (or `-r`)                                         | flag                           | causes plot to be of refinement level rather than any integrated quantity                                   |
| `--axes` (or `-a`)                                                     | `pixel`, `rg`, `cm`, or `muas` | overrides default axes labels (default is last entry in list available from file metadata and other inputs) |
| `--max_level` (or `-l`)                                                | integer                        | maximum refinement level to use for plotting                                                                |
| `--vmin`, `--vmax`                                                     | floating point                 | color scale limits (by default chosen based on image data and type of data being plotted)                   |
| `--cmap`, (or `-c`)                                                    | string                         | name of colormap (by default chosen based on type of data being plotted)                                    |
| `--notex`                                                              | flag                           | disables linking Matplotlib with TeX (useful on systems where this has not been configured)                 |

### Plotting renderings

The script `plot_render.py` is used for visualizing false-color renderings produced by Blacklight. It uses adaptively refined data where available. This script is used in the [[Renderings]] tutorial.

The always-required inputs are

| Variable        | Type    | Description                                       |
| --------------- | ------- | ------------------------------------------------- |
| `filename_data` | string  | name of Blacklight output to analyze              |
| `filename_plot` | string  | name of image file to (over)write                 |
| `rendering`     | integer | number (starting at 1) of rendering to be plotted |

Possibly-required input is

| Variable               | Type           | Description                   | Required when  |
| ---------------------- | -------------- | ----------------------------- | -------------- |
| `--distance` (or `-d`) | floating point | distance to source in parsecs | axes in &mu;as |

Optional inputs are

| Variable                | Type                           | Description                                                                                                 |
| ----------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `--axes` (or `-a`)      | `pixel`, `rg`, `cm`, or `muas` | overrides default axes labels (default is last entry in list available from file metadata and other inputs) |
| `--max_level` (or `-l`) | integer                        | maximum refinement level to use for plotting                                                                |
| `--notex`               | flag                           | disables linking Matplotlib with TeX (useful on systems where this has not been configured)                 |

### Plotting true-color images

The script `plot_true_color.py` will take multi-frequency intensities produced by Blacklight, self-consistently shift those frequencies, and construct a "true-color" image from the data. The result corresponds to the colors a human observer would see if moving at the appropriate velocity toward or away from the source. The script uses adaptively refined data where available. It is used in the [[True Colors]] tutorial.

The always-required inputs are

| Variable            | Type           | Description                                             |
| ------------------- | -------------- | ------------------------------------------------------- |
| `filename_data`     | string         | name of Blacklight output to analyze                    |
| `filename_plot`     | string         | name of image file to (over)write                       |
| `central_frequency` | floating point | frequency in Hz to be shifted to center of visual range |

Possibly-required input is

| Variable               | Type           | Description                   | Required when  |
| ---------------------- | -------------- | ----------------------------- | -------------- |
| `--distance` (or `-d`) | floating point | distance to source in parsecs | axes in &mu;as |

Optional inputs are

| Variable                | Type                           | Description                                                                                                 |
| ----------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `--central_wavelength`  | floating point                 | wavelength in nm to which `central_frequency` is to be shifted (default is 550.0)                           |
| `--axes` (or `-a`)      | `pixel`, `rg`, `cm`, or `muas` | overrides default axes labels (default is last entry in list available from file metadata and other inputs) |
| `--max_level` (or `-l`) | integer                        | maximum refinement level to use for plotting                                                                |
| `--y_max` (or `-y`)     | floating point                 | overrides XYZ normalization (essentially the inverse of exposure)                                           |
| `--notex`               | flag                           | disables linking Matplotlib with TeX (useful on systems where this has not been configured)                 |

### Joining outputs

The script `join_outputs.py` will take one or more Blacklight npz files as input, extract the desired datasets, and create a new file with this data. In particular, the new file will contain the union of all adaptive data, with no duplication. This can be used to quickly add a small amount of new refinement to an expensive calculation, as done in the [[Adaptive Ray Tracing]] tutorial. It can also be used to circumvent memory limits when trying to produce very high resolution images: one can produce coarse image data with successive small regions that are refined by large amounts, never having too many rays in one instance of Blacklight, which can then be merged together. Finally, this script can also be used to extract a subset of the data in a file. It should only ever be used on multiple inputs if those files contain exactly the same data except for possibly the refinement structure.

The always-required inputs are

| Variable             | Type                | Description                                             |
| -------------------- | ------------------- | ------------------------------------------------------- |
| `--inputs` (or `-i`) | one or more strings | names of Blacklight npz outputs to read and join        |
| `--output` (or `-o`) | strings             | name of new Blacklight npz output to write              |

Optional input is

| Variable            | Type                | Description                                                                      |
| ------------------- | ------------------- | -------------------------------------------------------------------------------- |
| `--names` (or `-n`) | one or more strings | names of datasets to extract (all datasets present will be extracted if omitted) |

The valid names are all [npz output fields](https://github.com/c-white/blacklight/wiki/Outputs#numpy-npz-outputs) except `mass_msun`, `width`, `frequency`, and `adaptive_*`, so long as they are in all files named by `--inputs`.