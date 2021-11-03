### Inputs

Integration proceeds in either Cartesian Kerr&ndash;Schild coordinates (`ray_flat = false`, making use of <var>a</var>&nbsp;=&nbsp;`simulation_a` or <var>a</var>&nbsp;=&nbsp;`formula_spin`) or Minkowski coordinates. Termination conditions are set by `ray_terminate` and possibly <var>f</var><sub>term</sub>&nbsp;=&nbsp;`ray_factor`. The integrator can be Dormand&ndash;Prince (DP), 4th-order Runge&ndash;Kutta (RK4), or 2nd-order Runge&ndash;Kutta (RK2), as determined by `ray_integrator`.

A fractional step size is given by <var>f</var><sub>step</sub>&nbsp;=&nbsp;`ray_step`. Smaller values lead to more integration points being used for RK4 and RK2; the accuracy of DP is not directly affected by this parameter. In all cases, smaller values lead to more sample points during the integration of the radiative transfer equation.

A maximum of `ray_max_steps` can be taken. If this parameter is too low, Blacklight will issue warnings for geodesics that do not naturally terminate in this many steps. If no warnings are issued, there is no effect of making this value larger other than allocating more memory.

The parameters `ray_max_retries`, <var>f</var><sub>abs</sub>&nbsp;=&nbsp;`ray_tol_abs`, and <var>f</var><sub>rel</sub>&nbsp;=&nbsp;`ray_tol_rel` control details of DP integration.

### Equations

Blacklight integrates the geodesic equation in the form\
&emsp;d <var>x</var><sup><var>&mu;</var></sup> / d <var>&lambda;</var> = <var>g</var><sup><var>&mu;&nu;</var></sup> <var>k</var><sub><var>&nu;</var></sub>,\
&emsp;d <var>k</var><sub><var>t</var></sub> / d <var>&lambda;</var> = 0,\
&emsp;d <var>k</var><sub><var>i</var></sub> / d <var>&lambda;</var> = &minus;(1/2) (&part;<sub><var>i</var></sub><var>g</var><sup><var>&mu;&nu;</var></sup>) <var>k</var><sub><var>&mu;</var></sub>  <var>k</var><sub><var>&nu;</var></sub>.\
Additionally, DP integration relies on tracking the proper distance via\
&emsp;d <var>s</var> / d <var>&lambda;</var> = &minus;(<var>g</var><sub><var>i</var>'<var>j</var>'</sub> <var>k</var><sup><var>i</var>'</sup> <var>k</var><sup><var>j</var>'</sup>)<sup>1/2</sup>,\
where <var>g</var><sub><var>i</var>'<var>j</var>'</sub>&nbsp;=&nbsp;<var>g</var><sub><var>ij</var></sub> are the components spatial metric on surfaces of constant time, and <var>k</var><sup><var>i</var>'</sup>&nbsp;=&nbsp;<var>k</var><sup><var>i</var></sup>&nbsp;&minus;&nbsp;(<var>g</var><sup><var>ti</sup>&nbsp;/&nbsp;<var>g</var><sup><var>tt</sup>)&nbsp;<var>k</var><sup><var>t</var></sup> are the spatial components of <var>k</var> in this normal frame.

The normalization of <var>k</var> (equivalently, the normalization of <var>&lambda;</var>) is set by the [[Exact Camera Definition]]. The choices of actual frequency in Hz and length scale in cm do not affect geodesic integration.

Note that <var>k</var> is always taken to be future directed and pointed parallel (not anti-parallel) to the direction in which real photons propagate. Integration backward from the camera proceeds via negative steps in <var>&lambda;</var>.

### Termination

If, while being integrated backward in <var>&lambda;</var>, a ray ever attains a coordinate <var>r</var> greater than the camera's radial coordinate, with <var>r</var> increasing, then the ray is terminated.

An inner termination radius <var>r</var><sub>in</sub> is defined as follows. If `ray_terminate = photon`, then the prograde photon sphere is used:\
&emsp;<var>r</var><sub>in</sub> = 2 (1 + cos(2 / 3 &times; cos<sup>&minus;1</sup>(&minus;|<var>a</var>|))).\
Otherwise, the outer horizon <var>r</var><sub>hor</sub>&nbsp;=&nbsp;1&nbsp;+&nbsp;(1&nbsp;&minus;&nbsp;<var>a</var><sup>2</sup>)<sup>1/2</sup> is calculated. If `ray_terminate = multiplicative`, then\
&emsp;<var>r</var><sub>in</sub> = <var>r</var><sub>hor</sub> &times; <var>f</var><sub>term</sub>;\
If `ray_terminate = additive`, then\
&emsp;<var>r</var><sub>in</sub> = <var>r</var><sub>hor</sub> + <var>f</var><sub>term</sub>.\
Rays are terminated whenever <var>r</var> goes below <var>r</var><sub>in</sub>.

### Dormand&ndash;Prince

The DP integrator (generally the preferred choice) is selected with `ray_integrator = dp`. It is a 7-stage, 5th-order Runge&ndash;Kutta integrator with adaptive step sizes, defined in [1980 JCoAM 6 19](https://doi.org/10.1016/0771-050X(80)90013-3) as RK5(4)7M. For each step, the derivatives provided by the substeps are combined into both a 5th-order step and a 4th-order step. The difference between these steps is used to evaluate if a smaller step should be taken instead, or if the step size can be increased going forward. The 5th-order step is then taken and the process is repeated.

In Blacklight's implementation, the error <var>&epsilon;</var> is defined as follows. Let <var>y</var> be the vector of 8 evolved variables <var>y</var><sub><var>i</var></sub> (4 contravariant positions and 4 covariant momenta, including one that is conserved). For each <var>i</var>, define a scale\
&emsp;<var>s</var><sub><var>i</var></sub> = <var>f</var><sub>abs</sub> + <var>f</var><sub>rel</sub> max(|<var>y</var><sub><var>i</var></sub><sup>init</sup>|, |<var>y</var><sub><var>i</var></sub><sup>(5)</sup>|)\
and a difference\
&emsp;<var>&Delta;</var><sub><var>i</var></sub> = |<var>y</var><sub><var>i</var></sub><sup>(5)</sup> &minus; <var>y</var><sub><var>i</var></sub><sup>(4)</sup>|,\
where <var>y</var><sup>init</sup> is the state at the beginning of the step, and <var>y</var><sup>(5)</sup> and <var>y</var><sup>(4)</sup> are the respective estimates of the state at the end of the step. Then\
&emsp;<var>&epsilon;</var> = max<sub><var>i</var></sub>(<var>&Delta;</var><sub><var>i</var></sub> / <var>s</var><sub><var>i</var></sub>).\
If <var>&epsilon;</var>&nbsp;&gt;&nbsp;1, the step is reattempted with a smaller &Delta;<var>&lambda;</var>, with no more than `ray_max_retries` allowed.

After a full step is taken, the state and its derivatives at the beginning and end of the step, together with a 4th-order estimate of the state at the midpoint, define a unique quartic that can be used to obtain a 4th-order estimate of the state anywhere in the interval, as explained in [1986 MaCom 46 135](https://doi.org/10.1090/S0025-5718-1986-0815836-3). The midpoint is stored for integrating the radiative transfer equation.

This integrator might take steps that will be too large for the radiation integration later, especially in flat spacetime. Whenever the product of <var>f</var><sub>step</sub> with the radial coordinate at the midpoint is larger than the proper distance traversed in the step, the aforementioned quartic interpolation is used to subdivide the step.

### 4th-order Runge&ndash;Kutta

RK4 is selected with `ray_integrator = rk4`. The Butcher tableau is given by
```
 0  |
1/2 | 1/2
1/2 |  0  1/2
 1  |  0   0   1
     ----------------
      1/6 1/3 1/3 1/6
```

Step sizes are variable but not adaptive. Given <var>r</var> at the beginning of the step, the full step is defined by\
&emsp;&Delta;<var>&lambda;</var> = <var>f</var><sub>step</sub> (<var>r</var> &minus; <var>r</var><sub>hor</sub>).\
`ray_max_retries`, `ray_tol_abs`, and `ray_tol_rel` have no effect.

### 2nd-order Runge&ndash;Kutta

RK2 is selected with `ray_integrator = rk2`. The Butcher tableau is given by
```
0 |
1 |  1
   ----------------
    1/2 1/2
```
This is also known as Heun's method.

Step sizes are variable but not adaptive. Given <var>r</var> at the beginning of the step, the full step is defined by\
&emsp;&Delta;<var>&lambda;</var> = <var>f</var><sub>step</sub> (<var>r</var> &minus; <var>r</var><sub>hor</sub>).\
`ray_max_retries`, `ray_tol_abs`, and `ray_tol_rel` have no effect.
