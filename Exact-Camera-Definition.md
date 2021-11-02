### Inputs

Blacklight supports either a plane-parallel camera (`camera_type = plane`) or a pinhole camera (`camera_type = pinhole`). In either case, the camera is defined by a coordinate-frame contravariant position (<var>x</var><sup><var>r</var></sup>,&nbsp;<var>x</var><sup><var>&theta;</var></sup>,&nbsp;<var>x</var><sup><var>&phi;</var></sup>), specified by `camera_{r,th,ph}`; a normal-frame contravariant velocity (<var>u</var><sup><var>r</var>'</sup>,&nbsp;<var>u</var><sup><var>&theta;</var>'</sup>,&nbsp;<var>u</var><sup><var>&phi;</var>'</sup>), specified by `camera_u{r,th,ph}n`; and a covariant momentum (<var>k</var><sub>r</sub>,&nbsp;<var>k</var><sub>&theta;</sub>,&nbsp;<var>k</var><sub>&phi;</sub>), with the same components in both the coordinate and normal frames, specified by `camera_k_{r,th,ph}`. It also has a rotation angle <var>&psi;</var>&nbsp;=&nbsp;`camera_rotation`*<var>&pi;</var>/180, a width <var>w</var>&nbsp;=&nbsp;`camera_width`, and a linear resolution <var>N</var>&nbsp;=&nbsp;`camera_resolution`.

The vector components are understood to be in spherical Kerr-Schild coordinates, unless `ray_flat = true`, in which case they are spherical coordinates in Minkowski spacetime. The below definitions assume the metric is the appropriate one given `ray_flat`. Units are assumed to be such that <var>c</var>, <var>G</var>, and the black hole mass </var>M</var> are unity.

### General calculations

Given the 3+1 coefficients <var>&alpha;</var>&nbsp;=&nbsp;(&minus;<var>g</var><sup><var>tt</var></sup>)<sup>&minus;1/2</sup> and <var>&beta;</var>&nbsp;=&nbsp;&minus;<var>g</var><sup><var>ti</var></sup>&nbsp;/&nbsp;<var>g</var><sup><var>tt</var></sup>, the coordinate velocity is calculated as\
&emsp;<var>u</var><sup><var>t</var>'</sup> = (1 + <var>g</var><sub><var>ij</var></sub> <var>u</var><sup><var>i</var>'</sup> <var>u</var><sup><var>j</var>'</sup>)<sup>1/2</sup>,\
&emsp;<var>u</var><sup><var>t</var></sup> = <var>u</var><sup><var>t</var>'</sup> / <var>&alpha;</var>,\
&emsp;<var>u</var><sup><var>i</var></sup> = <var>u</var><sup><var>i</var>'</sup> &minus; <var>u</var><sup><var>t</var>'</sup> <var>&beta;</var><sup><var>i</var></sup> / <var>&alpha;</var>.

*[Additional equations to be added]*

Consider a pixel with horizontal and vertical indices <var>i</var>,<var>j</var>&nbsp;&in;&nbsp;{0,&nbsp;&hellip;,&nbsp;<var>N</var>&minus;1}. Define the coefficients\
&emsp;<var>a</var> = ((<var>i</var> + 1/2) / <var>N</var> &minus; 1/2) <var>w</var>,\
&emsp;<var>b</var> = ((<var>j</var> + 1/2) / <var>N</var> &minus; 1/2) <var>w</var>.

### Plane-parallel camera

For each pixel, define the displacements\
&emsp;<var>&Delta;x</var><sup><var>&mu;</var><sub>c</sub>''</sup> = <var>a</var> <var>H</var><sup><var>&mu;</var><sub>c</sub>''</sup> + <var>b</var> <var>V</var><sup><var>&mu;</var><sub>c</sub>''</sup>,\
&emsp;<var>&Delta;x</var><sup><var>t</var><sub>c</sub></sup> = <var>u</var><sup><var>t</var><sub>c</sub></sup> <var>&Delta;x</var><sup><var>t</var><sub>c</sub>''</sup> &minus; <var>u</var><sub><var>i</var><sub>c</sub></sub> <var>&Delta;x</var><sup><var>i</var><sub>c</sub>''</sup> / <var>u</var><sub><var>t</var><sub>c</sub></sub>,\
&emsp;<var>&Delta;x</var><sup><var>i</var><sub>c</sub></sup> = <var>&Delta;x</var><sup><var>i</var><sub>c</sub>''</sup> + <var>u</var><sup><var>i</var><sub>c</sub></sup> <var>&Delta;x</var><sup><var>t</var><sub>c</sub>''</sup>.\
The pixel's position is then\
&emsp;<var>x</var><sub>0</sub><sup><var>&mu;</var><sub>c</sub></sup> = <var>x</var><sup><var>&mu;</var><sub>c</sub></sup> + <var>&Delta;x</var><sup><var>&mu;</var><sub>c</sub></sup>.\
Each pixel has the same spatial momentum components:\
&emsp;<var>k</var><sub>0</sub><sup><var>i</var><sub>c</sub></sup> = <var>N</var><sup><var>i</var><sub>c</sub></sup>.

### Pinhole camera

Each pixel has the same position\
&emsp;<var>x</var><sub>0</sub><sup><var>&mu;</var><sub>c</sub></sup> = <var>x</var><sup><var>&mu;</var><sub>c</sub></sup>.\
Define the normalizations\
&emsp;<var>n</var> = (<var>a</var><sup>2</sup> + <var>b</var><sup>2</sup> + (<var>x</var><sup><var>r</var></sup>)<sup>2</sup>)<sup>1/2</sup>,\
&emsp;<var>f</var><sub><var>N</var></sub> = <var>x</var><sup><var>r</var></sup> / <var>n</var>,\
&emsp;<var>f</var><sub><var>H</var></sub> = &minus;<var>a</var> / <var>n</var>,\
&emsp;<var>f</var><sub><var>V</var></sub> = &minus;<var>b</var> / <var>n</var>.\
Then in the camera frame we have the momentum\
&emsp;<var>k</var><sub>0</sub><sup><var>t</var><sub>c</sub>''</sup> = <var>N</var><sup><var>t</var><sub>c</sub></sup>,\
&emsp;<var>k</var><sub>0</sub><sup><var>i</var><sub>c</sub>''</sup> = <var>f</var><sub><var>N</var></sub> <var>N</var><sup><var>i</var><sub>c</sub></sup> + <var>f</var><sub><var>H</var></sub> <var>H</var><sup><var>i</var><sub>c</sub></sup> + <var>f</var><sub><var>V</var></sub> <var>V</var><sup><var>i</var><sub>c</sub></sup>.\
In the coordinate frame, the pixel momentum is\
&emsp;<var>k</var><sub>0</sub><sup><var>i</var><sub>c</sub></sup> = <var>k</var><sub>0</sub><sup><var>i</var><sub>c</sub>''</sup> + <var>u</var><sup><var>i</var><sub>c</sub></sup> <var>k</var><sub>0</sub><sup><var>t</var><sub>c</sub>''</sup>.
