### Preparing and running the code

Here we will explore a number of auxiliary quantities Blacklight can calculate for each ray. As some of these only apply to simulations, we begin by generating mock simulation data:
```
scripts/generate_mock_simulation.py data/mock.athdf
```

Next, we modify `input/example_simulation.input` from its original form to turn on additional outputs. Simultaneously, we can disable calculation of intensity, and we can also increase the resolution:
```
output_file        = output/auxiliary.npz
camera_resolution  = 128
image_light        = false
image_time         = true
image_length       = true
image_lambda       = true
image_emission     = true
image_tau          = true
image_lambda_ave   = true
image_emission_ave = true
image_tau_int      = true
image_crossings    = true
```

We can now run the code:
```
bin/blacklight input/example_simulation.input
```

The file `output/auxiliary.npz` contains 27 2D arrays of values. The plotting script can access these via the `-n` argument. We will show some of them for illustration.

### Quantities that measure geometry

The coordinate time from the ray's origin (its termination point when being traced backward from the camera, `time`) is shown via
```
scripts/plot_image.py output/auxiliary.npz plots/aux_time.png -a rg -n time
```
Note the negative values, indicating the rays have traveled forward in time to the camera. This data is particularly useful for planning slow-light calculations, as well as for getting a sense for how much elapsed time is being neglected when using the fast-light approximation.

[<img src="images/aux_time.png" alt="image of time" width="50%">](images/aux_time.png)

The proper length (`length`) and affine parameter (`lambda`) of each ray convey similar information, including the sharp dichotomy between rays that trace back to the horizon and those that escape the domain. For example,
```
scripts/plot_image.py output/auxiliary.npz plots/aux_length.png -a rg -n length
```

[<img src="images/aux_length.png" alt="image of length" width="50%">](images/aux_length.png)

`time` and `length` are independent of frequency, while `lambda` scales with frequency. In this latter case, if multiple frequencies are used, the array will have a leading dimension indexing frequency, and the plotting script will need to be told (via the `-f` parameter`) which 2D slice to plot.

Another quantity of interest is `crossings`. This measures the number of times a geodesic crosses the plane passing through the origin and orthogonal to the camera's line of sight. That is, this reports the order of the photon ring seen in a given pixel. This can be visualized with
```
scripts/plot_image.py output/auxiliary.npz plots/aux_crossings.png -a rg -n crossings
```

[<img src="images/aux_crossings.png" alt="image of plane crossings" width="50%">](images/aux_crossings.png)

### Quantities that measure light

Blacklight can measure total unpolarized emission along each ray, neglecting absorption, storing the result in `emission`.

Another very useful quantity is optical depth, which essentially measures absorption without emission, stored in `tau`. Like with `lamdba`, these quantities are frequency dependent. We can plot optical depth via
```
scripts/plot_image.py output/auxiliary.npz plots/aux_tau.png -a rg -n tau
```

[<img src="images/aux_tau.png" alt="image of optical depth" width="50%">](images/aux_tau.png)

### Quantities that measure simulation variables

Each of `lambda`, `emission`, and `tau` has associated with it a corresponding scheme for calculating a weighted average of a variable along each ray. The code does this for 7 variables: total mass density `rho`, electron number density `n_e`, total gas pressure `p_gas`, dimensionless electron temperature `Theta_e`, fluid-frame magnetic field strength `B`, plasma `sigma`, and plasma `beta_inverse`. The output .npz file will contain `{lambda_ave,emission_ave,tau_int}_<q>` for each `<q>` if the appropriate input flag is set to true. See [Radiative Transfer Integration](https://github.com/c-white/blacklight/wiki/Radiative-Transfer-Integration#auxiliary-images) for details.

For example, the affine-parameter-averaged density is shown via
```
scripts/plot_image.py output/auxiliary.npz plots/aux_rho.png -a rg -n lambda_ave_rho
```

[<img src="images/aux_rho.png" alt="image of affine-parameter-averaged density" width="50%">](images/aux_rho.png)

The emission-averaged pressure magnetization is shown via
```
scripts/plot_image.py output/auxiliary.npz plots/aux_beta_inverse.png -a rg -n emission_ave_beta_inverse
```

[<img src="images/aux_beta_inverse.png" alt="image of emission-averaged inverse beta" width="50%">](images/aux_beta_inverse.png)

The `tau_int_<q>` quantities use optical depth to average `<q>` in such a way as to not consider regions obscured from the camera by absorption. The electron temperature can be plotted in this way via
```
scripts/plot_image.py output/auxiliary.npz plots/aux_theta_e.png -a rg -n tau_int_Theta_e
```

[<img src="images/aux_theta_e.png" alt="image of tau-weighted electron temperature" width="50%">](images/aux_theta_e.png)
