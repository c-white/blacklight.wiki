With intensity information at multiple frequencies, it is a relatively simple matter to self-consistently redshift/blueshift the intensities into the visible and calculate the "true" color seen by the human eye given the resulting spectrum in each pixel. These colors can then be matched with RGB values, to the extent they lie inside the RGB gamut. The files `input/example_true_color.input` and `scripts/plot_true_color.py` illustrate how this is done.

To begin, we choose to work with mock simulation data:
```
scripts/generate_mock_simulation.py data/mock.athdf
```
This can be done just as easily with `model_type = formula`, though the resulting images are often less interesting and inspiring.

For a first image, modify the input file to rename the output:
```
output_file = output/true_color.npz
```
Now run Blacklight and plot the results:
```
bin/blacklight input/example_true_color.input
scripts/plot_true_color.py output/true_color.npz plots/true_color_550.png -f 2.3e11 -a rg
```

[<img src="images/true_color_550.png" alt="true-color image centered at 550 nm" width="50%">](images/true_color_550.png)

The image is mostly white, with slight hints of red and blue. This is expected, as synchrotron emission is broadly peaked (relative to the factor of approximately 2 in frequency seen by the human eye). Near the peak, the spectrum is flat, which we see as white when appropriately blueshifted. Off the peak, the spectrum is sloped with essentially no features, which we see as redish or blueish.

We have told the plotting script to employ a frequency shift that maps 230&nbsp;GHz onto a central wavelength (default: 550&nbsp;nm). From the input file we can see that the dataset contains 10 frequencies, spaced linearly in wavelength from 150&nbsp;GHz to 330&nbsp;GHz. The plotting script expects the ray-traced frequencies to cover the range 390&ndash;830&nbsp;nm after being shifted, which corresponds to original frequencies covering (230&nbsp;GHz)&nbsp;&times;&nbsp;550&nbsp;/&nbsp;830&nbsp;&approx;&nbsp;152&nbsp;GHz to (230&nbsp;GHz)&nbsp;&times;&nbsp;550&nbsp;/&nbsp;390&nbsp;&approx;&nbsp;324&nbsp;GHz.

We can shift 230&nbsp;GHz to different wavelengths (equivalently, shift different frequencies to 550&nbsp;nm). Before asking the plotting script to do this, we should expand the range of frequencies used, or else the script will warn that the coverage is possibly insufficient. Change the input file as follows:
```
output_file           = output/true_color_wide.npz
image_num_frequencies = 17
image_frequency_start = 1.1e11
image_frequency_end   = 4.2e11
```
This will provide sufficient range for our purposes, with sampling almost as dense as before. (As an experiment, one can change the number of frequencies from 10 to 20 in the first example, to see that the true-color image barely changes.)

Now we can run the code and plot the results with different shifts:
```
bin/blacklight input/example_true_color.input
scripts/plot_true_color.py output/true_color_wide.npz plots/true_color_400.png -f 2.3e11 --central_wavelength 400.0 -a rg
```

[<img src="images/true_color_400.png" alt="true-color image centered at 400 nm" width="50%">](images/true_color_400.png)

```
scripts/plot_true_color.py output/true_color_wide.npz plots/true_color_700.png -f 2.3e11 --central_wavelength 700.0 -a rg
```

[<img src="images/true_color_700.png" alt="true-color image centered at 700 nm" width="50%">](images/true_color_700.png)

Finally, we can see how Doppler boosting of synchrotron radiation affects its broadband color and intensity. Modify the input file again:
```
output_file           = output/true_color_edge.npz
camera_th             = 80.0
image_num_frequencies = 10
image_frequency_start = 1.5e11
image_frequency_end   = 3.3e11
```
This time we have a nearly edge-on viewing angle:
```
bin/blacklight input/example_true_color.input
scripts/plot_true_color.py output/true_color_edge.npz plots/true_color_edge.png -f 2.3e11 -a rg
```

[<img src="images/true_color_edge.png" alt="edge-on true-color image" width="50%">](images/true_color_edge.png)