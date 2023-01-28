### Unpolarized radiation

An unpolarized image is produced if `image_light = true` and `image_polarization = false`.

The unpolarized transfer equation is employed in the form\
&emsp;d<var>I</var>/d<var>&lambda;</var> = <var>j</var><sub><var>I</var></sub> - <var>&alpha;</var><sub><var>I</var></sub> <var>I</var>,\
where <var>I</var>&nbsp;=&nbsp;<var>I</var><sub><var>&nu;</var></sub>/<var>&nu;</var><sup>3</sup>, <var>j</var><sub><var>I</var></sub>&nbsp;=&nbsp;<var>j</var><sub><var>&nu;</var></sub>/<var>&nu;</var><sup>2</sup>, and <var>&alpha;</var><sub><var>I</var></sub>&nbsp;=&nbsp;<var>&alpha;</var><sub><var>&nu;</var></sub>&nbsp;<var>&nu;</var>. The coefficients are assumed constant over each segment of each ray, yielding an exact solution for each step of\
&emsp;<var>I</var><sup>+</sup> = exp(&minus;&Delta;<var>&tau;</var>) (<var>I</var><sup>&minus;</sup> + expm1(&Delta;<var>&tau;</var>) <var>j</var><sub><var>I</var></sub> / <var>&alpha;</var><sub><var>I</var></sub>), <var>&alpha;</var><sub><var>I</var></sub> &gt; 0 and &Delta;<var>&tau;</var> &lt; &Delta;<var>&tau;</var><sub>max</sub>;\
&emsp;<var>I</var><sup>+</sup> = <var>j</var><sub><var>I</var></sub> / <var>&alpha;</var><sub><var>I</var></sub>, <var>&alpha;</var><sub><var>I</var></sub> &gt; 0 and &Delta;<var>&tau;</var> &ge; &Delta;<var>&tau;</var><sub>max</sub>;\
&emsp;<var>I</var><sup>+</sup> = <var>I</var><sup>&minus;</sup> + <var>j</var><sub><var>I</var></sub> &Delta;<var>&lambda;</var>, <var>&alpha;</var><sub><var>I</var></sub> = 0.\
Here &Delta;<var>&tau;</var>&nbsp;=&nbsp;<var>&alpha;</var><sub><var>I</var></sub>&nbsp;&Delta;<var>&lambda;</var>, and Blacklight fixes &Delta;<var>&tau;</var><sub>max</sub>&nbsp;=&nbsp;100.

### Polarized radiation

A polarized image is produced if `image_light = true` and `image_polarization = true`. This is only supported for simulation data (`model_type = simulation`).

Blacklight uses the polarization convention that positive Q corresponds to a vertical electric field at the camera, negative Q is horizontal, positive U runs from upper left to bottom right, and negative U runs from upper right to bottom left. The standard electric-vector position angle `atan2(U, Q) / 2.0` is measured counterclockwise from the up direction. Positive V corresponds to the electromagnetic field rotating counterclockwise over time as seen by the observer. This agrees with [2021 ApJL 910 L13](https://doi.org/10.3847/2041-8213/abe4de), for example. Note that a given feature in an image will have its Q and U values rotated as the `camera_rotation` parameter is varied.

The most commonly used formula for relativistic Faraday rotation due to thermal electrons traces back to [2016 MNRAS 462 115](https://doi.org/10.1093/mnras/stw1526), equation (B14). Note the relativistic correction factor has the wrong asymptotic behavior in the low-temperature limit. Blacklight ensures this becomes unity in that limit, as it should.

The polarized transfer equation is solved in the manner presented in [2018 MNRAS 475 43](https://doi.org/10.1093/mnras/stx3162). That is, the equation is written as both\
&emsp;d<var>S</var><sub><var>A</var></sub>/d<var>&lambda;</var> = <var>J</var><sub><var>A</var></sub> &minus; <var>M</var><sub><var>AB</var></sub> <var>S</var><sub><var>B</var></sub> + (spacetime curvature terms)\
and\
&emsp;d<var>N</var><sup><var>&alpha;&beta;</var></sup>/d<var>&lambda;</var> = &minus;<var>k</var><sup><var>&gamma;</var></sup> (<var>&Gamma;</var><sup><var>&alpha;</var></sup><sub><var>&gamma;&delta;</var></sub> <var>N</var><sup><var>&delta;&beta;</var></sup> &minus; <var>&Gamma;</var><sup><var>&beta;</var></sup><sub><var>&gamma;&delta;</var></sub> <var>N</var><sup><var>&alpha;&delta;</var></sup>) + (coupling terms).\
Here <var>S</var> is the vector of Lorentz-invariant Stokes parameters; <var>J</var> is the vector of Lorentz-invariant polarized emissivities; <var>M</var> is the matrix of Lorentz-invariant polarized absorptivities and rotativities; <var>N</var> is the complex, Hermitian coherency tensor that encodes <var>S</var>; <var>&Gamma;</var> is the collection of connection coefficients; and <var>k</var> is the geodesic momentum.

Each step &Delta;<var>&lambda;</var> is evolved via Strang splitting. First, <var>N</var> is evolved via the second equation, sans coupling terms, for &Delta;<var>&lambda;</var>/2. Next, the radiation state is transformed from <var>N</var> to <var>S</var> and evolved via the first equation, sans spacetime curvature terms, for &Delta;<var>&lambda;</var>. Finally, the state is transformed back to <var>N</var> and evolved for &Delta;<var>&lambda;</var>/2 with the second equation again.

As with the unpolarized case, the coupling step is solved exactly assuming constant Lorentz-invariant coefficients. The full solution is given in a number of sources, such as [1977 ApJ 214 522](https://doi.org/10.1086/155278), [1985 SoPh 97 239](https://doi.org/10.1007/BF00165988), and [2018 MNRAS 475 43](https://doi.org/10.1093/mnras/stx3162). The latter also gives simplified formulas for cases where certain coefficients vanish, and these are used when applicable. If `image_rotation_split = true`, the coupling step is itself Strang split into an emission/absorption half step, a rotation/conversion full step, and an emission absorption half step. This option may run faster, but may also sacrifice accuracy and/or numerical robustness.

### Auxiliary images

A number of extra quantities can be integrated along geodesics if desired, yielding 2D "image" arrays.

`image_time = true` produces an array with the coordinate light travel times (in seconds) along each geodesic, from the termination point to the camera. This can be useful for planning slow-light calculations. `image_length = true` produces an array with proper distances (in centimeters) along each geodesic. See [Geodesic Integration](https://github.com/c-white/blacklight/wiki/Geodesic-Integration#equations) for the definition of proper distance.

`image_lambda = true` produces an array of total affine parameter (in centimeter-seconds) along each geodesic. The overall normalization is arbitrary but well defined according to the [[Exact Camera Definition]]. `image_emission = true` produces the image one would get if all coupling coefficients except <var>j</var><sub><var>I</var></sub> were ignored. Note that the result is the Lorentz invariant <var>I</var><sub><var>&nu;</var></sub>/<var>&nu;</var><sup>3</sup>, unlike the normal image of <var>I</var><sub><var>&nu;</var></sub> produced by `image_light = true`. `image_tau = true` produces an array of total optical depth along each geodesic.

The previous three images each have an associated average or integral of 7 physical quantities that can be produced for `model_type = simulation`. The quantities are total rest-mass density (in grams per cubic centimeter), electron number density (in number per cubic centimeter, influenced by `plasma_mu` and `plasma_ne_ni`), gas pressure (in dynes per square centimeter), dimensionless electron temperature (influenced by `plasma_mu`, `plasma_ne_ni`, `plasma_model`, and possibly `plasma_rat_low` and `plasma_rat_high`), fluid-frame magnetic field strength (in gauss), plasma sigma, and the reciprocal of plasma beta. For each local quantity <var>q</var> above, `image_lambda_ave` will calculate\
&emsp;<var>Q</var> = (&int; <var>q</var> d<var>&lambda;</var>) / (&int; d<var>&lambda;</var>),\
`image_emission_ave` will calculate\
&emsp;<var>Q</var> = (&int; <var>q</var> <var>j</var><sub><var>I</var></sub> d<var>&lambda;</var>) / (&int; <var>j</var><sub><var>I</var></sub> d<var>&lambda;</var>),\
and `image_tau_int` will calculate the solution to\
&emsp;d<var>Q</var>/d<var>&tau;</var> = <var>q</var> - <var>Q</var>\
in much the same way as the unpolarized radiative transfer equation is solved [above](#unpolarized-radiation) (including accounting for &Delta;<var>&tau;</var><sub>max</sub>). Again, &Delta;<var>&tau;</var>&nbsp;=&nbsp;<var>&alpha;</var><sub><var>I</var></sub>&nbsp;&Delta;<var>&lambda;</var>. This last set of images is meant to produce a value <var>Q</var> that represents the typical values of <var>q</var> in regions that most influence the light along that ray. In particular, values of  <var>q</var> hidden behind a photosphere do not contribute, unlike with the other two averages.

Finally, `image_crossings = true` produces an array of counting integers (though saved as doubles). The value in each pixel is the number of times the given geodesic crosses the plane orthogonal to the line of sight. Specifically, every time &sum;<sub><var>i</var></sub> <var>x</var><sup><var>i</var></sup> <var>x</var><sub>cam</sub><sup><var>i</var></sup> (evaluated in Cartesian Kerr&ndash;Schild, for position <var>x</var> along the geodesic and fixed camera position <var>x</var><sub>cam</sub>) changes sign, the count is incremented by 1.

### Renderings

The same 7 quantities <var>q</var> described [above](#auxiliary-images) can be used to make `render_num_images` separate renderings. Rendering number <var>n</var> will have `render_<n>_num_features` different features simultaneously contributing to the image. Feature number <var>m</var> specifies <var>q</var> with `render_<n>_<m>_quantity` (`rho`, `n_e`, `p_gas`, `Theta_e`, `B`, `sigma`, or `beta_inverse`) and is colored by either `render_<n>_<m>_rgb` (specifying a tuple of sRGB255 color coordinates) or `render_<n>_<m>_xyz` (specifying a tuple of CIE XYZ1 color coordinates).

If `render_<n>_<m>_type = fill`, then all regions with `render_<n>_<m>_min`&nbsp;&le;&nbsp;<var>q</var>&nbsp;&le;&nbsp;`render_<n>_<m>_max` will be treated as emitting light with the chosen color with optical depth &Delta;<var>&tau;</var>&nbsp;=&nbsp;&Delta;<var>s</var>&nbsp;/&nbsp;<var>s</var><sub><var>&tau;</var></sub>, where <var>s</var> is the proper distance defined in [Geodesic Integration](https://github.com/c-white/blacklight/wiki/Geodesic-Integration#equations) and <var>s</var><sub><var>&tau;</var></sub>&nbsp;=&nbsp;`render_<n>_<m>_tau_scale`&nbsp;&times;&nbsp;cm.

If `render_<n>_<m>_type` is `thresh`, `rise`, or `fall`, then any time <var>q</var> changes along a geodesic across `render_<n>_<m>_thresh` (in the appropriate direction, integrating toward the camera), light with the chosen color and with opacity `render_<n>_<m>_opacity` will be blended into the light of the ray.

### Slow light

All image types (unpolarized radiation, polarized radiation, auxiliary images, and renderings) can be treated either with the fast-light approximation (`slow_light_on = false`) or with slow light (`slow_light_on = true`). Slow light is also compatible with adaptive ray tracing. Slow light is only compatible with `model_type = simulation`.

Slow light will make `slow_num_images` images spaced in coordinate time (geometric units) by `slow_dt`, starting at `slow_t_start`, numbering output files from `slow_offset` to `slow_offset`&nbsp;+&nbsp;`slow_num_images`&nbsp;&minus;&nbsp;1. The set of files specified by `simulation_file`, `simulation_start`, and `simulation_end` (requiring `simulation_multiple = true`) will be loaded `slow_chunk_size` at a time. Each sample point along a geodesic will gather data from either the nearest snapshot in time (`slow_interp = false`), or else values will be linearly interpolated in time between the two adjacent snapshots (`slow_interp = true`).

### Adaptive ray tracing

Adaptive ray tracing can be enabled for all image types (unpolarized radiation, polarized radiation, auxiliary images, and renderings) with `adaptive_max_level`&nbsp;&gt;&nbsp;0. Adaptive ray tracing is compatible with slow light, and it can be used with any `model_type`. It requires `image_light = true`, as the intensity of light is used to determine which regions of the image should be refined. Light at frequency `adaptive_frequency_num` (ranging from 1 to `image_num_frequencies`) is used in this determination.

With adaptive ray tracing, the root image of <var>N</var><sub>0</sub><sup>2</sup> pixels (<var>N</var><sub>0</sub>&nbsp;=&nbsp;`camera_resolution`) is divided into blocks of <var>N</var><sub>a</sub><sup>2</sup> pixels (<var>N</var><sub>a</sub>&nbsp;=&nbsp;`adaptive_block_size`). Once ray tracing has been performed at root level (level 0), each block is evaluated as to whether it needs refinement. Any block needing refinement is divided into 4 blocks, each of <var>N</var><sub>a</sub><sup>2</sup> pixels, and these blocks are ray traced. This procedure continues up to at most `adaptive_max_level` successive refinements of any block beyond root level.

Refinement is triggered as follows. For each of 5 tests, if `adaptive_<test>_frac`&nbsp;&ge;&nbsp;0, then any block with more than a fraction `adaptive_<test>_frac` of rays exceeding `adaptive_<test>_cut` in the appropriate statistic <var>R</var> will be refined. `<test>` can be:
- `val`: <var>R</var>&nbsp;=&nbsp;<var>I</var><sub><var>&nu;</var></sub>, with each ray tested;
- `abs_grad`: <var>R</var>&nbsp;=&nbsp;((&Delta;<sub><var>x</var></sub><var>I</var><sub><var>&nu;</var></sub>)<sup>2</sup>&nbsp;+&nbsp;(&Delta;<sub><var>y</var></sub><var>I</var><sub><var>&nu;</var></sub>)<sup>2</sup>)<sup>1/2</sup>, with each ray tested;
- `rel_grad`: <var>R</var>&nbsp;=&nbsp;((&Delta;<sub><var>x</var></sub><var>I</var><sub><var>&nu;</var></sub>&nbsp;/&nbsp;<var>I</var><sub><var>&nu;</var></sub>)<sup>2</sup>&nbsp;+&nbsp;(&Delta;<sub><var>y</var></sub><var>I</var><sub><var>&nu;</var></sub>&nbsp;/&nbsp;<var>I</var><sub><var>&nu;</var></sub>)<sup>2</sup>)<sup>1/2</sup>, with each ray tested;
- `abs_lapl`: <var>R</var>&nbsp;=&nbsp;|&Delta;<sub><var>x</var></sub><sup>2</sup><var>I</var><sub><var>&nu;</var></sub>&nbsp;+&nbsp;&Delta;<sub><var>y</var></sub><sup>2</sup><var>I</var><sub><var>&nu;</var></sub>|, with each ray not on the perimeter of the block tested;
- `rel_lapl`: <var>R</var>&nbsp;=&nbsp;|&Delta;<sub><var>x</var></sub><sup>2</sup><var>I</var><sub><var>&nu;</var></sub>&nbsp;/&nbsp;<var>I</var><sub><var>&nu;</var></sub>&nbsp;+&nbsp;&Delta;<sub><var>y</var></sub><sup>2</sup><var>I</var><sub><var>&nu;</var></sub>&nbsp;/&nbsp;<var>I</var><sub><var>&nu;</var></sub>|, with each ray not on the perimeter of the block tested.

The &Delta;'s are appropriate discretizations of difference operators on the grid along the horizontal and vertical directions. They are appropriately modified near the block perimeter. In particular, block evaluation never uses data from adjacent other blocks. Any time <var>R</var> is not finite (as might would happen, e.g., with `fallback_nan = true`), the ray is not counted one way or the other for calculating `adaptive_<test>_frac`.

In addition, refinement can be forced based on position, akin to static mesh refinement in a grid code. For each <var>n</var> from 1 to `adaptive_num_regions` inclusive, a rectangular region with a minimum refinement level is defined. If a block's level is less than both `adaptive_max_level` and `adaptive_region_<n>_level` and its center lies strictly within the rectangle defined by `adaptive_region_<n>_{x,y}_{min,max}`, then it is refined. Note that, unlike static refinement in Athena++, this does not guarantee the entire rectangle is at the given level, as it is based on block centers being in the region rather than the block overlapping the region. A hypothetical block might satisfy this requirement but not even exist if its parent's center falls outside the region.

The grid structure in Blacklight is similar to that of Athena++. If there are <var>N</var> pixels in a dimension, this corresponds to <var>N</var>&nbsp;+&nbsp;1 equidistant ``faces``, each characterized by a position and a momentum. Pixel centers (i.e., initial positions and momenta for the geodesics) are taken to be the means of their adjoining faces. As a result, the pixel centers of refined regions do not coincide with those of other refinement levels. This is illustrated in the following diagram, where a root grid (black) of 8<sup>2</sup> pixels is divided into blocks of 4<sup>2</sup>, one of which is refined (blue) into 4 blocks of 4<sup>2</sup> each. The geodesic initial conditions are calculated at the dots.

[<img src="images/adaptive_grid.png" alt="layout of adaptive grid" width="50%">](images/adaptive_grid.png)

Unlike with Athena++, results from all lower refinement levels are calculated and output. The scripts `calculate_flux.py`, `plot_image.py`, `plot_render.py`, and `plot_true_color.py` all only use the highest refinement level available at each location in the image plane.

### Domain cuts

Regions of the domain can be excluded in the sense that rays will propagate through them without being affected by matter (including magnetic fields), whether in the form of synchrotron radiation, averages and integrals of simulation quantities, or renderings of simulation quantities. Path-length-like quantities are still accumulated, and polarization components are still mixed by propagating through a curved spacetime.

For `model_type = simulation`, if `cut_<q>_min`&nbsp;&ge;&nbsp;0 and <var>q</var>&nbsp;&lt;&nbsp;`cut_<q>_min` in a region, or if `cut_<q>_max`&nbsp;&ge;&nbsp;0 and <var>q</var>&nbsp;&gt;&nbsp;`cut_<q>_max` in a region, then the region is excluded. <var>q</var> can be any of the 7 values described [above](#auxiliary-images) (`<q>` is then `rho`, `n_e`, `p_gas`, `theta_e`, `b`, `sigma`, or `beta_inverse`), where the cuts thresholds are assumed to be given in CGS units.

Let the Cartesian (Kerr&ndash;Schild or Minkowski as appropriate) coordinates of the camera center be (<var>x</var><sub>c</sub>, <var>y</var><sub>c</sub>, <var>z</var><sub>c</sub>). For any `model_type`, if `cut_omit_near = true`, then any location (<var>x</var>, <var>y</var>, <var>z</var>) with <var>x</var>&nbsp;<var>x</var><sub>c</sub>&nbsp;+&nbsp;<var>y</var>&nbsp;<var>y</var><sub>c</sub>&nbsp;+&nbsp;<var>z</var>&nbsp;<var>z</var><sub>c</sub>&nbsp;&gt;&nbsp;0 is excluded. Likewise, if `cut_omit_far = true`, then any location with <var>x</var>&nbsp;<var>x</var><sub>c</sub>&nbsp;+&nbsp;<var>y</var>&nbsp;<var>y</var><sub>c</sub>&nbsp;+&nbsp;<var>z</var>&nbsp;<var>z</var><sub>c</sub>&nbsp;&lt;&nbsp;0 is excluded.

Let <var>r</var> be the radial coordinate (Kerr&ndash;Schild or Minkowski as appropriate) of a location. If `cut_omit_in`&nbsp;&ge;&nbsp;0 and <var>r</var>&nbsp;&lt;&nbsp;`cut_omit_in`, or if `cut_omit_out`&nbsp;&ge;&nbsp;0 and <var>r</var>&nbsp;&gt;&nbsp;`cut_omit_out`, the location is excluded.

Let <var>&theta;</var> be the polar coordinate of a location. If |<var>&theta;</var>-<var>&pi;</var>/2|&nbsp;&gt;&nbsp;`cut_midplane_theta`&nbsp;&gt;&nbsp;0, or if |<var>&theta;</var>-<var>&pi;</var>/2|&nbsp;&lt;&nbsp;`cut_midplane_theta`&nbsp;&lt;&nbsp;0, the location is excluded.

Let <var>z</var> be the vertical coordinate of a location. If |<var>z</var>|&nbsp;&gt;&nbsp;`cut_midplane_z`&nbsp;&gt;&nbsp;0, or if |<var>z</var>|&nbsp;&lt;&nbsp;`cut_midplane_z`&nbsp;&lt;&nbsp;0, the location is excluded.

If `cut_omit_plane = true` then any location with (<var>x</var>&nbsp;&minus;&nbsp;<var>x</var><sub>o</sub>)&nbsp;<var>x</var><sub>n</sub>&nbsp;+&nbsp;(<var>y</var>&nbsp;&minus;&nbsp;<var>y</var><sub>o</sub>)&nbsp;<var>y</var><sub>n</sub>&nbsp;+&nbsp;(<var>z</var>&nbsp;&minus;&nbsp;<var>z</var><sub>o</sub>)&nbsp;<var>z</var><sub>n</sub>&nbsp;&lt;&nbsp;0 is excluded. `cut_plane_origin` sets <var>x</var><sub>o</sub>, <var>y</var><sub>o</sub>, and <var>z</var><sub>o</sub>, and `cut_plane_normal` sets <var>x</var><sub>n</sub>, <var>y</var><sub>n</sub>, and <var>z</var><sub>n</sub>. This is a generalization of `cut_omit_near`  and `cut_omit_far`.
