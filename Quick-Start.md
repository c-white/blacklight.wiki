### 1. Installation

Follow the [[Installation]] instructions, which can be summarized as

```
git clone https://github.com/c-white/blacklight.git
cd blacklight
make -j
```

### 2. Running the code

#### 2a. Formula

Take a look at `input/quick_formula.input`. These are all the parameters needed to reproduce Test 1 from the EHT code comparison paper, [2020 ApJ 897 148](https://doi.org/10.3847/1538-4357/ab96c6). The physical scenario is exactly the same and the camera follows the given specification (though this is not 100% complete). Rays terminate when within 5&nbsp;&times;&nbsp;10<sup>&minus;4</sup>&nbsp;<var>r</var><sub>g</sub> of the horizon; the paper specifies 1&nbsp;&times;&nbsp;10<sup>&minus;4</sup>&nbsp;<var>r</var><sub>g</sub> but uses different values in practice; going further is computationally expensive and has negligible effect on the results.

You might want to edit the `num_threads` parameter to match what is available on your system.

To run the code, simply point the executable to the input file. Given the relative paths in the input file, this should be done in the `blacklight/` directory:

```
bin/blacklight input/quick_formula.input
```

The code should take roughly 20 seconds on 4 cores. When it finishes, `output/quick_formula.npy` will contain the image data.

#### 2b. Simulation

Blacklight is designed to easily interface with [Athena++](https://github.com/PrincetonUniversity/athena-public-version) GRMHD outputs. Due to their size, no such sample outputs are included here.

If you have such a file, take a look at `input/quick_simulation.input`. This will read a file `data/simulation.athdf` and produce an image data file `output/quick_simulation.npy`. The parameters specify a black hole mass the same as Sgr A\*, with a camera positioned at 50&nbsp;<var>r</var><sub>g</sub>, 45&deg; off the north pole. To run the code, simply point it to the input file:

```
bin/blacklight input/quick_simulation.input
```

You can use any Athena++ HDF5 output file under the following conditions:

- The simulation must be in GRMHD.
- The simulation must be 3D.
- The simulation must cover the full 360&deg; in azimuth.
- The simulation should go all the way to the poles.
- The machine running Blacklight must currently be little-endian to read the file.

### 3. Analysis and plotting

#### 3a. Description of outputs

Output files (e.g. `output/quick_formula.npy` or `output/quick_simulation.npy`) contain arrays in standard Python NumPy .npy format. The array is in (<var>y</var>, <var>x</var>) order: the first coordinate runs from bottom to top, while the second runs from left to right. The pixel values are specific intensity in erg s<sup>&minus;1</sup> cm<sup>&minus;2</sup> sr<sup>&minus;1</sup> Hz<sup>&minus;1</sup>. This format does not save any additional data.

#### 3b. Calculating total flux

A convenience script for getting a total flux is included in `scripts/`. This can be applied to the formula output from step 2a as follows:

```
scripts/calculate_flux.py output/quick_formula.npy -m 4.063e6 -d 7.778e3 -w 30.0
```

Here `4.063e6` is an approximation to the mass in solar masses corresponding to <var>r</var><sub>g</sub>&nbsp;=&nbsp;6&nbsp;&times;&nbsp;10<sup>11</sup>&nbsp;cm, `7.778e3` is an approximation to the prescribed distance in parsecs of 2.4&nbsp;&times;&nbsp;10<sup>22</sup>&nbsp;cm, and `30.0` is `im_width` from the input file. The result should be

```
F_nu = 1.6595017528471687 Jy
```

(The code comparison paper has results ranging from 1.6465&nbsp;Jy to 1.6694&nbsp;Jy.)

#### 3c. Plotting the image

Another convenience script can be used to make a quick plot of the data:

```
scripts/plot_image.py output/quick_formula.npy plots/quick_formula.png
```

`plots/quick_formula.png` will then be a plot of specific intensity. Currently, when using .npy files, the axes in this plot only count pixels.