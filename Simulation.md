### 1. Installation

Follow the [[Installation]] instructions, which can be summarized as

```
git clone https://github.com/c-white/blacklight.git
cd blacklight
make -j
```

### 2. Generating mock data

Blacklight is designed to easily interface with [Athena++](https://github.com/PrincetonUniversity/athena-public-version) GRMHD outputs. Due to their size, no sample outputs from real simulations are included with Blacklight. However, a utility is provided for generating a file in the same format with a simple physical description:

```
scripts/generate_mock_simulation.py data/mock.athdf
```

will create a new mock data file that can be used like any Athena++ output. Running `scripts/generate_mock_simulation.py -h` will display the many control parameters whose defaults can be overridden. For this example, we will use the default file generated above.

### 3. Running the code

Take a look at `input/example_simulation.input`. This will read a file `data/mock.athdf` and produce an image data file `output/example_simulation.npz`. The parameters specify a black hole mass the same as Sgr A\*, with a camera positioned at 50&nbsp;<var>r</var><sub>g</sub>, 45&deg; off the north pole.

You might want to edit the `num_threads` parameter to match what is available on your system.

To run the code, simply point the executable to the input file. Given the relative paths in the input file, this should be done in the `blacklight/` directory:

```
bin/blacklight input/example_simulation.input
```

The code should take a couple seconds on 4 cores. When it finishes, `output/example_simulation.npz` will contain the image data.

You can use any Athena++ HDF5 output file under the following conditions:

- The simulation must be in GRMHD.
- The simulation must be 3D.
- The simulation must cover the full 360&deg; in azimuth.
- The simulation should go all the way to the poles.
- The machine running Blacklight must currently be little-endian to read the file.

### 3. Analysis

The output is a standard Python NumPy npz file, containing NumPy arrays. The primary data array, `I_nu`, contains intensities in CGS units (erg&nbsp;s<sup>&minus;1</sup>&nbsp;cm<sup>&minus;2</sup>&nbsp;sr<sup>&minus;1</sup>&nbsp;Hz<sup>&minus;1</sup>). It is in (<var>y</var>, <var>x</var>) order: the first coordinate runs from bottom to top, while the second runs from left to right.

A convenience script for getting a total flux is included in `scripts/`. This can be applied to the output from step 2 as follows:

```
scripts/calculate_flux.py output/example_simulation.npz -d 8.178e3
```

The number given is a distance to the source in parsecs. Other necessary metadata (such as the width of the image) is already stored in the output file. The result should be

```
F_nu = 1.7995649656166812 Jy
```

### 4. Plotting

Another convenience script can be used to make a quick plot of the data:

```
scripts/plot_image.py output/example_simulation.npz plots/example_simulation.png
```

`plots/example_simulation.png` will then be a plot of specific intensity. As the plotting script does not have access to the distance, it cannot mark the axes in &mu;as. We can supply this distance, however:

```
scripts/plot_image.py output/example_simulation.npz plots/example_simulation.png -d 8.178e3
```

The resulting image is:

[<img src="images/example_simulation.png" alt="example simulation image" width="50%">](images/example_simulation.png)

The full range of plotting options can be printed with `scripts/plot_image.py -h`.