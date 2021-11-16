### Introduction to adaptive ray tracing

Adaptive ray tracing in Blacklight is fully compatible with all other features (e.g. polarization, auxiliary images, false-color renderings, multiple frequencies, and slow light). The code divides the image into blocks, and each block is flagged for refinement based on certain criteria. Refined blocks are divided into 4 new blocks and the corresponding part of the image is retraced at double the linear resolution. The process repeats until no more blocks are flagged for refinement (possibly because all blocks that would meet the criteria are already at `adaptive_max_level`).

Currently, criteria apply only to the intensity data <var>I</var><sub><var>&nu;</var></sub>, or else are based only on location in the image plane. See [Modifying refinement criteria](#modifying-refinement-criteria) below for how the code can be changed to do more.

The work done tracing geodesics and sampling simulations at refinement levels beyond the root level is not carried over to other images when `simulation_multiple = true`, nor is it stored in checkpoints.

More mathematical details can be found in [Radiative Transfer Integration](https://github.com/c-white/blacklight/wiki/Radiative-Transfer-Integration#adaptive-ray-tracing).

### Adding refinement

First, make sure mock data exists:
```
scripts/generate_mock_simulation.py data/mock.athdf
```
While adaptive ray tracing works for formulas, the mock data presents more rich and realistic features.

Next, modify `input/example_adaptive.input` with the following change:
```
output_file = output/adaptive_1.npz
```
Take a look at the "Adaptive parameters" section. It indicates that 1 level beyond root is allowed, with the image divided into blocks with 8<sup>2</sup> pixels. Refinement is triggered by more than a quarter of samples in a block having a pixel-by-pixel Laplacian in intensity, normalized by intensity, exceeding unity.

Now we can run Blacklight and plot the results:
```
bin/blacklight input/example_adaptive.input
scripts/plot_image.py output/adaptive_1.npz plots/adaptive_1_i.png -d 8.178e3 --vmax=4.0e-4
```

[<img src="images/adaptive_1_i.png" alt="intensity with maximum level 1" width="50%">](images/adaptive_1_i.png)

The plotting script automatically shows the highest refinement level in a region (unless overridden with the `-l` parameter). In anticipation of comparing to later images, we fix the color scale. As can be seen from the pixelation pattern, different parts of the image are at different resolutions.

A very useful plot for adaptive ray tracing is that of refinement level as a function of location in the image. This can be made from any Blacklight output with refinement, no matter what optional data is included in the file. Here, we have
```
scripts/plot_image.py output/adaptive_1.npz plots/adaptive_1_level.png -d 8.178e3 -r
```

[<img src="images/adaptive_1_level.png" alt="refinement level with maximum level 1" width="50%">](images/adaptive_1_level.png)

As we can see, the central region of the image has been refined. We can inspect other quantities that should have sharp features near the photon ring, such as circular polarization or optical depth.
```
scripts/plot_image.py output/adaptive_1.npz plots/adaptive_1_v.png -d 8.178e3 -v --vmax=5.5e-6
```

[<img src="images/adaptive_1_v.png" alt="circular polarizationo with maximum level 1" width="50%">](images/adaptive_1_v.png)

```
scripts/plot_image.py output/adaptive_1.npz plots/adaptive_1_tau.png -d 8.178e3 -n tau --vmin 0.0 --vmax 11.0
```

[<img src="images/adaptive_1_tau.png" alt="optical depth with maximum level 1" width="50%">](images/adaptive_1_tau.png)

### Adding more refinement

We can easily add another 2 levels of refinement to parts of the image. Modify the input file with
```
output_file        = output/adaptive_3a.npz
adaptive_max_level = 3
```

Now rerun the code and plot the intensity:
```
bin/blacklight input/example_adaptive.input
scripts/plot_image.py output/adaptive_3a.npz plots/adaptive_3a_i.png -d 8.178e3 --vmax=4.0e-4
```

[<img src="images/adaptive_3a_i.png" alt="preliminary intensity with maximum level 3" width="50%">](images/adaptive_3a_i.png)

The image has gotten sharper in areas, but parts of the photon ring seem poorly resolved. We can confirm this by plotting refinement levels themselves:
```
scripts/plot_image.py output/adaptive_3a.npz plots/adaptive_3a_level.png -d 8.178e3 -r
```

[<img src="images/adaptive_3a_level.png" alt="preliminary refinement level with maximum level 3" width="50%">](images/adaptive_3a_level.png)

### Adjusting refinement parameters

In ray tracing as in grid-based fluid dynamics, there is a certain art to achieving good results with adaptive refinement. Our initial Laplacian criterion was not bad, but we will need something more to highlight the photon ring. Rather than tuning the Laplacian parameters, we will add another criterion in the form of the pixel-by-pixel gradient of intensity. As much of the photon ring features a jump in intensity of at least 5&nbsp;&times;&nbsp;10<sup>&minus;5</sup> (CGS) across a single pixel, we make the following modifications:
```
output_file            = output/adaptive_3b.npz
ray_max_steps          = 3000
adaptive_abs_grad_cut  = 5.0e-5
adaptive_abs_grad_frac = 0.01
```
As there are only 64 pixels in a block, the last line ensures that any block where even a single pixel is near a sufficiently steep gradient will be refined. We also increase `ray_max_steps`, since some of the many new geodesics clustering near the photon ring will need more steps to properly terminate.

This time, we find a very sharp photon ring:
```
bin/blacklight input/example_adaptive.input
scripts/plot_image.py output/adaptive_3b.npz plots/adaptive_3b_i.png -d 8.178e3 --vmax=4.0e-4
```

[<img src="images/adaptive_3b_i.png" alt="intensity with maximum level 3" width="50%">](images/adaptive_3b_i.png)

In fact, the second-order photon ring is visible in some pixels. We can confirm that the refinement criteria focused on the photon ring:
```
scripts/plot_image.py output/adaptive_3b.npz plots/adaptive_3b_level.png -d 8.178e3 -r
```

[<img src="images/adaptive_3b_level.png" alt="refinement level with maximum level 3" width="50%">](images/adaptive_3b_level.png)

The circular polarization and optical depth images are correspondingly sharp:
```
scripts/plot_image.py output/adaptive_3b.npz plots/adaptive_3b_v.png -d 8.178e3 -v --vmax=5.5e-6
```

[<img src="images/adaptive_3b_v.png" alt="circular polarization with maximum level 3" width="50%">](images/adaptive_3b_v.png)

```
scripts/plot_image.py output/adaptive_3b.npz plots/adaptive_3b_tau.png -d 8.178e3 -n tau --vmin 0.0 --vmax 11.0
```

[<img src="images/adaptive_3b_tau.png" alt="optical depth with maximum level 3" width="50%">](images/adaptive_3b_tau.png)

The images shown in this section have effective resolutions ranging from 32<sup>2</sup> to 256<sup>2</sup> in different locations. They use 12,352 rays, less than 20% of 256<sup>2</sup>.

### Merging outputs

Suppose we decide that the results in `output/adaptive_3b.npz` are good, but it would be nice to have slightly higher resolution on the left side of the image. It is possible to perform a separate run that only refines this region and to then create an output that contains the union of the blocks in both cases.

Here we will turn off adaptive refinement proper, and instead use image-plane location to trigger (static) refinement. Make the following changes to `input/example_adaptive.input`:
```
output_file             = output/adaptive_2.npz
adaptive_max_level      = 2
adaptive_abs_grad_cut   = 0.0
adaptive_abs_grad_frac  = -1.0
adaptive_rel_lapl_cut   = 0.0
adaptive_rel_lapl_frac  = -1.0
adaptive_num_regions    = 1
adaptive_region_1_level = 2
adaptive_region_1_x_min = -12.0
adaptive_region_1_x_max = -6.0
adaptive_region_1_y_min = -6.0
adaptive_region_1_y_max = 6.0
```

Now after running the code we will join the datasets with the provided script:
```
bin/blacklight input/example_adaptive.input
scripts/join_outputs.py -i output/adaptive_{2,3b}.npz -o output/adaptive_joined.npz
```

We can see the refinement level is higher on the left side of the image, without retracing the region near the photon ring at high resolution:
```
scripts/plot_image.py output/adaptive_joined.npz plots/adaptive_joined_level.png -r
```

[<img src="images/adaptive_joined_level.png" alt="refinement level of joined data" width="50%">](images/adaptive_joined_level.png)

At minimal computational cost, we have smoothed the image in that region:
```
scripts/plot_image.py output/adaptive_joined.npz plots/adaptive_joined_i.png
```

[<img src="images/adaptive_joined_i.png" alt="intensity of joined data" width="50%">](images/adaptive_joined_i.png)

This technique is also useful for assembling very high resolution images in cases where the memory required to produce such in image all at once is prohibitive.

### Other analysis scripts

The other plotting scripts (`plot_render.py` and `plot_true_color.py`) also work with adaptive data with no user input required. The flux-calculating script does this as well. You can try:
```
scripts/calculate_flux.py output/adaptive_1.npz -d 8.178e3
```
to find
```
I: F_nu = 1.726108527870851 Jy
Q: F_nu = 0.05460039702026976 Jy
U: F_nu = -0.06547823127822826 Jy
V: F_nu = 0.0008003397071188608 Jy
```
and
```
scripts/calculate_flux.py output/adaptive_3b.npz -d 8.178e3
```
to find
```
I: F_nu = 1.7325881537099712 Jy
Q: F_nu = 0.05364941642559461 Jy
U: F_nu = -0.0652688118398708 Jy
V: F_nu = 0.000724210500256263 Jy
```

### Modifying refinement criteria

Some problems may well require refinement criteria beyond the values, gradients, and curvatures of intensity accessible via input parameters. While rewriting the code to examine arbitrary variables can be quite involved, some simple modifications allow for much more general evaluation of refinement.

Each block is evaluated by `RadiationIntegrator::EvaluateBlock` in `src/radiation_integrator/radiation_adaptive.cpp`. Each of the five existing tests is its own paragraph, and it is a simple matter to add a new such test, change an existing one, or even delete one. A return value of `true` indicates the block should be refined. Blocks at the maximum level are never seen by this function.

While one could modify the code to enable more user input variables visible to this function, this would require changing 4 other parts of the code. For quick modifications, it might be worth simply recycling unused `adaptive_*_{cut,frac}` variables, which are used nowhere else.

If and only if `image_polarization = true`, this function actually has access to the other Stokes parameters. In this case `image_blocks[thread]` is a 3D array ordered (IQUV, <var>y</var>-index, <var>x</var>-index). For example, `image_blocks[thread](3,0,4)` accesses <var>V</var><sub><var>&nu;</var></sub> on the bottom row at the fifth pixel from the left.
