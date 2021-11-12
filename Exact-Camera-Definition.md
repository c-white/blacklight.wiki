### Inputs

Blacklight supports both a plane-parallel camera (`camera_type = plane`) and a pinhole camera (`camera_type = pinhole`). In either case, the camera is defined by a coordinate-frame contravariant position (<var>x</var><sup><var>r</var></sup>,&nbsp;<var>x</var><sup><var>&theta;</var></sup>,&nbsp;<var>x</var><sup><var>&phi;</var></sup>), specified by `camera_{r,th,ph}`; a normal-frame contravariant velocity (<var>u</var><sup><var>r</var>'</sup>,&nbsp;<var>u</var><sup><var>&theta;</var>'</sup>,&nbsp;<var>u</var><sup><var>&phi;</var>'</sup>), specified by `camera_u{r,th,ph}n`; and a covariant momentum (<var>k</var><sub>r</sub>,&nbsp;<var>k</var><sub>&theta;</sub>,&nbsp;<var>k</var><sub>&phi;</sub>), with the same components in both the coordinate and normal frames, specified by `camera_k_{r,th,ph}`. It also has a rotation angle <var>&psi;</var>&nbsp;=&nbsp;`camera_rotation`\*<var>&pi;</var>/180, a width <var>w</var>&nbsp;=&nbsp;`camera_width`, and a linear resolution <var>N</var>&nbsp;=&nbsp;`camera_resolution`.

The camera time <var>x</var><sup><var>t</var></sup> is either irrelevant (`slow_light_on = false`) or else set by `slow_t_start` plus the appropriate multiple of `slow_dt`.

Vector components are understood to be in spherical Kerr&ndash;Schild coordinates, unless `ray_flat = true`, in which case they are spherical coordinates in Minkowski spacetime. The below definitions assume the metric is the appropriate one given `ray_flat`. Components will be indexed with <var>&mu;</var> or <var>&nu;</var> (spacetime), or else by <var>i</var> or <var>j</var> (space) in spherical coordinates. We will also use Cartesian (Kerr&ndash;Schild or Minkowski) coordinates, indexed by <var>&alpha;</var> (spacetime), or else by <var>a</var>, <var>b</var>, or <var>c</var> (space).

Units are assumed to be such that <var>c</var>, <var>G</var>, and the black hole mass </var>M</var> are unity.

### General calculations

Given the 3+1 coefficients <var>&alpha;</var>&nbsp;=&nbsp;(&minus;<var>g</var><sup><var>tt</var></sup>)<sup>&minus;1/2</sup> and <var>&beta;</var><sup><var>i</var></sup>&nbsp;=&nbsp;&minus;<var>g</var><sup><var>ti</var></sup>&nbsp;/&nbsp;<var>g</var><sup><var>tt</var></sup>, the coordinate velocity is calculated as\
&emsp;<var>u</var><sup><var>t</var>'</sup> = (1 + <var>g</var><sub><var>ij</var></sub> <var>u</var><sup><var>i</var>'</sup> <var>u</var><sup><var>j</var>'</sup>)<sup>1/2</sup>,\
&emsp;<var>u</var><sup><var>t</var></sup> = <var>u</var><sup><var>t</var>'</sup> / <var>&alpha;</var>,\
&emsp;<var>u</var><sup><var>i</var></sup> = <var>u</var><sup><var>i</var>'</sup> &minus; <var>u</var><sup><var>t</var>'</sup> <var>&beta;</var><sup><var>i</var></sup> / <var>&alpha;</var>.

With the normal-frame metric\
&emsp;<var>g</var><sup><var>i</var>'<var>j</var>'</sup> = <var>g</var><sup><var>ij</var></sup> &minus; <var>g</var><sup><var>ti</var></sup> <var>g</var><sup><var>tj</var></sup> / <var>g</var><sup><var>tt</var></sup>,\
we can compute\
&emsp;<var>k</var><sub><var>t</var>'</sub> = &minus;(<var>g</var><sup><var>i</var>'<var>j</var>'</sup> <var>k</var><sub><var>i</var>'</sub> <var>k</var><sub><var>j</var>'</sub>)<sup>1/2</sup>\
and\
&emsp;<var>k</var><sub><var>t</var></sub> = <var>&alpha;</var> <var>k</var><sub><var>t</var>'</sub> <var>&beta;</var><sup><var>i</var></sup> <var>k</var><sub><var>i</var>'</sub>.

Spherical <var>u</var><sup><var>i</var></sup> and <var>k</var><sub><var>i</var></sub> can then be transformed into Cartesian <var>u</var><sup><var>a</var></sup> and <var>k</var><sub><var>a</var></sub> via the appropriate Jacobian.

Next, we transition to the camera frame, where the metric has components\
&emsp;<var>g</var><sup><var>a</var>''<var>b</var>''</sup> = <var>g</var><sup><var>ab</var></sup> + <var>u</var><sup><var>a</var></sup> <var>u</var><sup><var>b</var></sup>\
and\
&emsp;<var>g</var><sub><var>a</var>''<var>b</var>''</sub> = <var>g</var><sub><var>ab</var></sub> &minus; (<var>u</var><sub><var>a</var></sub> / <var>u</var><sub><var>t</var></sub>) <var>g</var><sub><var>tb</var></sub> &minus; (<var>u</var><sub><var>b</var></sub> / <var>u</var><sub><var>t</var></sub>) <var>g</var><sub><var>ta</var></sub> + (<var>u</var><sub><var>a</var></sub> <var>u</var><sub><var>b</var></sub> / (<var>u</var><sub><var>t</var></sub>)<sup>2</sup>) <var>g</var><sub><var>tt</var></sub>.\
We construct three useful unit vectors in this frame.

The first vector is the normal vector, pointing in the direction light is traveling. Given\
&emsp;<var>k</var><sub><var>t</var>''</sub> = <var>u</var><sup><var>&alpha;</var></sup> <var>k</var><sub><var>&alpha;</var></sub>,\
we define\
&emsp;<var>N</var><sub><var>a</var>''</sub> &prop; <var>k</var><sub><var>a</var></sub> &minus; (<var>u</var><sub><var>a</var></sub> / <var>u</var><sub><var>t</var></sub>) <var>k</var><sub><var>t</var></sub>,\
&emsp;<var>N</var><sup><var>t</var>''</sup> &prop; &minus;<var>k</var><sub><var>t</var>''</sub>,\
&emsp;<var>N</var><sup><var>a</var>''</sup> &prop; <var>g</var><sup><var>a</var>''<var>b</var>''</sup> <var>N</var><sub><var>b</var>''</sub>,\
where the proportionality constant is set by requiring <var>N</var><sub><var>a</var>''</sub>&nbsp;<var>N</var><sup><var>a</var>''</sup>&nbsp;=&nbsp;1. We then have the coordinate-frame components\
&emsp;<var>N</var><sup><var>t</var></sup> = <var>u</var><sup><var>t</var></sup> <var>N</var><sup><var>t</var>''</sup> &minus; <var>u</var><sub><var>a</var></sub> <var>N</var><sup><var>a</var>''</sup> / <var>u</var><sub><var>t</var></sub>,\
&emsp;<var>N</var><sup><var>a</var></sup> = <var>N</var><sup><var>a</var>''</sup> + <var>u</var><sup><var>a</var></sup> <var>N</var><sup><var>t</var>''</sup>.

The second vector defines the vertical direction. Begin with a fiducial "up" vector <var>U</var> with components <var>U</var><sup><var>a</var>''</sup>&nbsp;=&nbsp;(0,&nbsp;0,&nbsp;1) in most cases, or with components <var>U</var><sup><var>a</var>''</sup>&nbsp;=&nbsp;(0,&nbsp;1,&nbsp;0) if the camera is placed directly on a polar axis. Then apply Gram&ndash;Schmidt:\
&emsp;<var>V</var><sup><var>t</var>''</sup> &prop; 0,\
&emsp;<var>V</var><sup><var>a</var>''</sup> &prop; <var>U</var><sup><var>a</var>''</sup> &minus; <var>U</var><sup><var>b</var>''</sup> <var>N</var><sub><var>b</var>''</sub> <var>N</var><sup><var>a</var>''</sup>,\
&emsp;<var>V</var><sub><var>a</var>''</sub> &prop; <var>g</var><sub><var>a</var>''<var>b</var>''</sub> <var>V</var><sup><var>b</var>''</sup>.\
<var>V</var> is normalized such that <var>V</var><sub><var>a</var>''</sub>&nbsp;<var>V</var><sup><var>a</var>''</sup>&nbsp;=&nbsp;1.

The third vector defines the horizontal direction. Let <var>D</var> be the determinant of the spatial metric <var>g</var><sub><var>a</var>''<var>b</var>''</sub>. Define\
&emsp;<var>H</var><sup><var>t</var>''</sup> = 0,\
&emsp;<var>H</var><sup><var>a</var>''</sup> = [<var>a</var> <var>b</var> <var>c</var>] <var>V</var><sub><var>b</var>''</sub> <var>N</var><sub><var>c</var>''</sub> / <var>D</var><sup>1/2</sup>,\
where [<var>a</var>&nbsp;<var>b</var>&nbsp;<var>c</var>] is the Levi&ndash;Civita symbol.

Before defining the pixels (i.e., the initial positions and momenta of the geodesics), we rotate the camera via the simultaneous replacements\
&emsp;<var>H</var> &rarr; cos(<var>&psi;</var>) <var>H</var> &minus; sin(<var>&psi;</var>) <var>V</var>,\
&emsp;<var>V</var> &rarr; cos(<var>&psi;</var>) <var>V</var> + sin(<var>&psi;</var>) <var>H</var>.

Consider a pixel with horizontal and vertical indices <var>i</var>,<var>j</var>&nbsp;&in;&nbsp;{0,&nbsp;&hellip;,&nbsp;<var>N</var>&minus;1}. Define the coefficients\
&emsp;<var>a</var> = ((<var>i</var> + 1/2) / <var>N</var> &minus; 1/2) <var>w</var>,\
&emsp;<var>b</var> = ((<var>j</var> + 1/2) / <var>N</var> &minus; 1/2) <var>w</var>.

### Plane-parallel camera

For each pixel, define the camera-frame displacements\
&emsp;&Delta;<var>x</var><sup><var>&alpha;</var>''</sup> = <var>a</var> <var>H</var><sup><var>&alpha;</var>''</sup> + <var>b</var> <var>V</var><sup><var>&alpha;</var>''</sup>,\
&emsp;&Delta;<var>x</var><sup><var>t</var></sup> = <var>u</var><sup><var>t</var></sup> &Delta;<var>x</var><sup><var>t</var>''</sup> &minus; <var>u</var><sub><var>a</var></sub> &Delta;<var>x</var><sup><var>a</var>''</sup> / <var>u</var><sub><var>t</var></sub>,\
&emsp;&Delta;<var>x</var><sup><var>a</var></sup> = &Delta;<var>x</var><sup><var>a</var>''</sup> + <var>u</var><sup><var>a</var></sup> &Delta;<var>x</var><sup><var>t</var>''</sup>.\
The pixel's position is then\
&emsp;<var>x</var><sub>pix</sub><sup><var>&alpha;</var></sup> = <var>x</var><sup><var>&alpha;</var></sup> + &Delta;<var>x</var><sup><var>&alpha;</var></sup>.\
Each pixel has the same spatial momentum components\
&emsp;<var>k</var><sub>pix</sub><sup><var>a</var></sup> = <var>N</var><sup><var>a</var></sup>.

### Pinhole camera

Each pixel has the same position\
&emsp;<var>x</var><sub>pix</sub><sup><var>&alpha;</var></sup> = <var>x</var><sup><var>&alpha;</var></sup>.\
Define the normalizations\
&emsp;<var>n</var> = (<var>a</var><sup>2</sup> + <var>b</var><sup>2</sup> + (<var>x</var><sup><var>r</var></sup>)<sup>2</sup>)<sup>1/2</sup>,\
&emsp;<var>f</var><sub><var>N</var></sub> = <var>x</var><sup><var>r</var></sup> / <var>n</var>,\
&emsp;<var>f</var><sub><var>H</var></sub> = &minus;<var>a</var> / <var>n</var>,\
&emsp;<var>f</var><sub><var>V</var></sub> = &minus;<var>b</var> / <var>n</var>.\
Then in the camera frame we have the momentum\
&emsp;<var>k</var><sub>pix</sub><sup><var>t</var>''</sup> = <var>N</var><sup><var>t</var></sup>,\
&emsp;<var>k</var><sub>pix</sub><sup><var>a</var>''</sup> = <var>f</var><sub><var>N</var></sub> <var>N</var><sup><var>a</var></sup> + <var>f</var><sub><var>H</var></sub> <var>H</var><sup><var>a</var></sup> + <var>f</var><sub><var>V</var></sub> <var>V</var><sup><var>a</var></sup>.\
In the coordinate frame, the pixel momentum is\
&emsp;<var>k</var><sub>pix</sub><sup><var>a</var></sup> = <var>k</var><sub>pix</sub><sup><var>a</var>''</sup> + <var>u</var><sup><var>a</var></sup> <var>k</var><sub>pix</sub><sup><var>t</var>''</sup>.

### Momentum

Given <var>k</var><sub>pix</sub><sup><var>a</var></sup>, <var>k</var><sub>pix</sub><sup><var>t</var></sup> is found such that <var>g</var><sub><var>&alpha;&beta;</var></sub>&nbsp;<var>k</var><sub>pix</sub><sup><var>&alpha;</var></sup>&nbsp;<var>k</var><sub>pix</sub><sup><var>&beta;</var></sup>&nbsp;=&nbsp;0. Outside the ergosphere, there is a unique positive root, corresponding to photons propagating forward in time. On the ergosphere, there is a unique root, also positive. Inside the ergosphere, there are two positive roots, and the lesser one is chosen.

The values of <var>k</var><sub>pix</sub><sup><var>&alpha;</var></sup> defined here fix the normalization of the affine parameter, which affects how the input `ray_step` is interpreted for the RK4 and RK2 integrators (see [[Geodesic Integration]]), as well as the overall scale of the `image_lambda` output.

Geodesic integration proceeds from the initial value problem of <var>x</var><sub>pix</sub><sup><var>&alpha;</var></sup> and <var>k</var><sup>pix</sup><sub><var>&alpha;</var></sub>&nbsp;=&nbsp;<var>g</var><sub><var>&alpha;&beta;</var></sub>(<var>x</var><sub>pix</sub>)&nbsp;<var>k</var><sub>pix</sub><sup><var>&beta;</var></sup>.

Each ray is understood to have an additional, internal normalization <var>f</var> for each frequency being traced. In the case of `image_normalization = camera`, this is set by &minus;<var>f</var>&nbsp;<var>k</var><sup>pix</sup><sub><var>&alpha;</var></sub>&nbsp;<var>u</var><sup><var>&alpha;</var></sup>&nbsp;=&nbsp;<var>&nu;</var> for each desired frequency <var>&nu;</var>, where the Cartesian components <var>u</var><sup><var>&alpha;</var></sup> are independent of pixel. For `image_normalization = infinity`, &minus;<var>f</var>&nbsp;<var>k</var><sup>pix</sup><sub><var>t</var></sub>&nbsp;=&nbsp;<var>&nu;</var>.
