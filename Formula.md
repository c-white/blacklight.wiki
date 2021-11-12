### 1. Installation

Follow the [[Installation]] instructions, which can be summarized as

```
git clone https://github.com/c-white/blacklight.git
cd blacklight
make -j 4
```

### 2. Running the code

Take a look at `input/example_formula.input`. These are all the parameters needed to reproduce Test 1 from the EHT code comparison paper, [2020 ApJ 897 148](https://doi.org/10.3847/1538-4357/ab96c6). The physical scenario is exactly the same and the camera follows the given specification (to the extent this is well defined). Rays terminate when within 5&nbsp;&times;&nbsp;10<sup>&minus;4</sup>&nbsp;<var>r</var><sub>g</sub> of the horizon. (The paper specifies 1&nbsp;&times;&nbsp;10<sup>&minus;4</sup>&nbsp;<var>r</var><sub>g</sub> but uses different values in practice; going further is computationally expensive and has negligible effect on the results.)

You might want to edit the `num_threads` parameter to match what is available on your system.

To run the code, simply point the executable to the input file. Given the relative paths in the input file, this should be done in the `blacklight/` directory:

```
bin/blacklight input/example_formula.input
```

The code should take roughly 10 seconds on 4 cores. When it finishes, `output/example_formula.npz` will contain the image data.

### 3. Analysis

The output is a standard Python NumPy npz file, containing NumPy arrays. The primary data array, `I_nu`, contains intensities in CGS units (erg&nbsp;s<sup>&minus;1</sup>&nbsp;cm<sup>&minus;2</sup>&nbsp;sr<sup>&minus;1</sup>&nbsp;Hz<sup>&minus;1</sup>). It is in (<var>y</var>, <var>x</var>) order: the first coordinate runs from bottom to top, while the second runs from left to right.

A convenience script for getting a total flux is included in `scripts/`. This can be applied to the output from step 2 as follows:

```
scripts/calculate_flux.py output/example_formula.npz -d 7.777870294666474e3
```

The number given is the prescribed distance of 2.4&nbsp;&times;&nbsp;10<sup>22</sup>&nbsp;cm in parsecs. Other necessary metadata (such as the width of the image) is already stored in the output file. The result should be

```
F_nu = 1.659822253110089 Jy
```

The code comparison paper has results ranging from 1.6465&nbsp;Jy to 1.6694&nbsp;Jy.

### 4. Plotting

Another convenience script can be used to make a quick plot of the data:

```
scripts/plot_image.py output/example_formula.npz plots/example_formula.png
```

`plots/example_formula.png` will then be a plot of specific intensity. As the plotting script does not have access to the distance, it cannot mark the axes in &mu;as. We can supply this distance, however. While we are at it, we can make the top of the colorbar a round number, and we can match the colormap of the paper:

```
scripts/plot_image.py output/example_formula.npz plots/example_formula.png -d 7.777870294666474e3 --vmax=1.0e-4 -c cubehelix
```

The resulting image is:

[<img src="images/example_formula.png" alt="example formula image" width="50%">](images/example_formula.png)

The full range of plotting options can be printed with `scripts/plot_image.py -h`.
