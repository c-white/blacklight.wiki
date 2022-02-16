### Preparing to make renderings

Here we will illustrate the use of false-color renderings, as well as domain cuts, for exploring simulation data.

First, generate mock data via
```
scripts/generate_mock_simulation.py data/mock.athdf
```

Next, examine `input/example_render.input`, in particular the section "Rendering parameters." The default is to make a single image with three features:
- Any ray segment with <var>&rho;</var>&nbsp;&ge;&nbsp;1.5&nbsp;&times;&nbsp;10<sup>&minus;17</sup>&nbsp;g&nbsp;cm<sup>&minus;3</sup> will be colored (106, 121, 247) in sRGB255 colorspace (corresponding to [XKCD cornflower](https://xkcd.com/color/rgb)), with an optical depth per unit length of (1.5&nbsp;&times;&nbsp;10<sup>13</sup>&nbsp;cm)<sup>&minus;1</sup>.
- Any ray segment with <var>&sigma;</var>&nbsp;&ge;&nbsp;1 will be colored (214, 76.5, 66.7) in sRGB255 colorspace (note that fractions are allowed), with an optical depth per unit length of (10<sup>13</sup>&nbsp;cm)<sup>&minus;1</sup>.
- Any ray passing through a <var>&beta;</var><sup>&minus;1</sup>&nbsp;=&nbsp;0.15 surface in either direction will be blended with the color (0.12, 0.246, 0.089) in CIE XYZ1 colorspace, with this new color having an opacity of 0.2.

For those interested in color theory, these three colors have the same lightness <var>J</var> and chroma <var>C</var>, with hue angles <var>h</var> separated by 120&deg; in the CIECAM02-UCS colorspace. Furthermore, the third color lies outside the RGB gamut, but this poses no problem for Blacklight, which works in XYZ space (as should be done when mixing light anyway). The output file specifies colors with XYZ as well. Clipping may occur in the plotting script for any final colors outside the representable gamut.

Note that, compared to `input/example_simulation.input`, a number of defaults have changed here, including:
- `camera_width` is larger, allowing for a zoomed-out view;
- `ray_flat = true`, which is useful for initial intuition about the rendered data;
- `ray_step` is smaller, to avoid a form of sample aliasing;
- `cut_sigma_max = -1.0`, to keep the high-<var>&sigma;</var> regions;
- `cut_omit_out = 45.0`, to avoid any artifacts from the edge of the domain.

### Flat and curved images

Change the input file to have
```
output_file = output/render_flat.npz
```

Then run the code and plot the resulting image with the included script:
```
bin/blacklight input/example_render.input
scripts/plot_render.py output/render_flat.npz plots/render_flat.png 1 -a rg
```

[<img src="images/render_flat.png" alt="rendering with flat spacetime" width="50%">](images/render_flat.png)

The dense disk midplane is blue, the magnetized jet is red, and a surface of constant plasma <var>&beta;</var> is green.

Now change the input file to trace rays that curve with gravity,
```
output_file = output/render_curved.npz
ray_flat    = false
```
and run the code:
```
bin/blacklight input/example_render.input
scripts/plot_render.py output/render_curved.npz plots/render_curved.png 1 -a rg
```

[<img src="images/render_curved.png" alt="rendering with curved spacetime" width="50%">](images/render_curved.png)

This better shows the environment each ray actually sees as it propagates when making real images. The strongly lensed image of the disk is easily seen as a crescent and a circular feature.

### Distinguishing near and far features

Change the input file to have
```
output_file  = output/render_near.npz
ray_flat     = false
cut_omit_far = true
```
Then run the code:
```
bin/blacklight input/example_render.input
scripts/plot_render.py output/render_near.npz plots/render_near.png 1 -a rg
```

[<img src="images/render_near.png" alt="rendering of features close to camera" width="50%">](images/render_near.png)

This only shows features that are near to the camera in the sense of being on the camera's side of a plane passing through the origin with normal pointing to the camera. The forward jet, part of the disk, and the circular lensed disk are still visible.

Now change the input file again:
```
output_file   = output/render_far.npz
ray_flat      = false
cut_omit_near = true
cut_omit_far  = false
```
Run the code to feature the opposite side of the domain:
```
bin/blacklight input/example_render.input
scripts/plot_render.py output/render_far.npz plots/render_far.png 1 -a rg
```

[<img src="images/render_far.png" alt="rendering of features far from camera" width="50%">](images/render_far.png)

Here we see the counter jet, the rest of the disk, and the crescent lensed disk.

### Cutting the domain with an arbitrary plane

As a final illustration of the power of cuts when combined with renderings, we will divide the domain at the midplane. First, modify the input file:
```
output_file   = output/render_top.npz
ray_flat      = false
cut_omit_near = false
cut_omit_far  = false
cut_plane     = true
```
Now run Blacklight and plot the results:
```
bin/blacklight input/example_render.input
scripts/plot_render.py output/render_top.npz plots/render_top.png 1 -a rg
```

[<img src="images/render_top.png" alt="rendering of features above midplane" width="50%">](images/render_top.png)

Here we can see that at least some of the crescent image is due to matter above the midplane.

The complementary image is obtained via
```
output_file      = output/render_bottom.npz
ray_flat         = false
cut_omit_near    = false
cut_omit_far     = false
cut_plane        = true
cut_plane_normal = 0.0,0.0,-1.0
```
with
```
bin/blacklight input/example_render.input
scripts/plot_render.py output/render_bottom.npz plots/render_bottom.png 1 -a rg
```

[<img src="images/render_bottom.png" alt="rendering of features below midplane" width="50%">](images/render_bottom.png)

In particular, this rendering shows that a small part of the southern jet region appears above the black hole, overlaid on the northern jet in the image. This fact would be difficult to detect in full intensity images.
