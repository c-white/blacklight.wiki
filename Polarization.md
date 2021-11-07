Polarized radiation is easily activated in Blacklight. It requires simulation data, so we will first generate mock data:
```
scripts/generate_mock_simulation.py data/mock.athdf
```

Next, we will modify `input/example_simulation.athdf` to turn on polarization, while also increasing resolution:
```
output_file        = output/polarization.npz
camera_resolution  = 128
image_polarization = true
```

The output file contains not only `I_nu`, but also `Q_nu`, `U_nu`, and `V_nu` as separate arrays. Each one can be plotted in turn with the included `scripts/plot_image.py` script. We will also show the axes in gravitational radii rather than the default centimeters.

```
scripts/plot_image.py output/polarization.npz plots/polarization_i.png -a rg
```

[<img src="images/polarization_i.png" alt="Stokes I" width="50%">](images/polarization_i.png)

```
scripts/plot_image.py output/polarization.npz plots/polarization_q.png -a rg -q
```

[<img src="images/polarization_q.png" alt="Stokes Q" width="50%">](images/polarization_q.png)

```
scripts/plot_image.py output/polarization.npz plots/polarization_u.png -a rg -u
```

[<img src="images/polarization_u.png" alt="Stokes U" width="50%">](images/polarization_u.png)

```
scripts/plot_image.py output/polarization.npz plots/polarization_v.png -a rg -v
```

[<img src="images/polarization_v.png" alt="Stokes V" width="50%">](images/polarization_v.png)

By default, <var>I</var><sub><var>&nu;</var></sub> has a linear colorbar ranging from 0 to the brightest pixel, while the other Stokes parameters have symmetric ranges just large enough to cover the range of pixel values.