Here we reproduce the 5 tests from the EHT code comparison paper, [2020 ApJ 897 148](https://doi.org/10.3847/1538-4357/ab96c6). The input file `input/example_formula.input` will be modified for the different cases, paying attention to some of the numerical controls.

The following variables should be set as indicated:
- Test 1:
    ```
    output_file   = output/formula_1.npz
    formula_spin  = 0.9
    formula_h     = 0.0
    formula_l0    = 0.0
    formula_alpha = -3.0
    formula_a     = 0.0
    camera_urn    = 0.0019980065868325484
    ray_factor    = 1.0e-4
    ray_max_steps = 32000
    ray_tol_abs   = 5.0e-9
    ray_tol_rel   = 5.0e-9
    ```
- Test 2:
    ```
    output_file   = output/formula_2.npz
    formula_spin  = 0.0
    formula_h     = 0.0
    formula_l0    = 1.0
    formula_alpha = -2.0
    formula_a     = 0.0
    camera_urn    = 0.001998006991026712
    ray_factor    = 1.0e-4
    ray_max_steps = 4000
    ray_tol_abs   = 1.0e-8
    ray_tol_rel   = 1.0e-8
    ```
- Test 3:
    ```
    output_file   = output/formula_3.npz
    formula_spin  = 0.9
    formula_h     = 3.3333333333333335
    formula_l0    = 1.0
    formula_alpha = 0.0
    formula_a     = 0.0
    camera_urn    = 0.0019980065868325484
    ray_factor    = 1.0e-4
    ray_max_steps = 32000
    ray_tol_abs   = 5.0e-9
    ray_tol_rel   = 5.0e-9
    ```
- Test 4:
    ```
    output_file   = output/formula_4.npz
    formula_spin  = 0.9
    formula_h     = 3.3333333333333335
    formula_l0    = 1.0
    formula_alpha = 0.0
    formula_a     = 1.0e5
    camera_urn    = 0.0019980065868325484
    ray_factor    = 1.0e-4
    ray_max_steps = 32000
    ray_tol_abs   = 5.0e-9
    ray_tol_rel   = 5.0e-9
    ```
- Test 5:
    ```
    output_file   = output/formula_5.npz
    formula_spin  = 0.9
    formula_h     = 33.333333333333336
    formula_l0    = 1.0
    formula_alpha = 0.0
    formula_a     = 1.0e6
    camera_urn    = 0.0019980065868325484
    ray_factor    = 1.0e-4
    ray_max_steps = 32000
    ray_tol_abs   = 5.0e-9
    ray_tol_rel   = 5.0e-9
    ```

In addition to setting the parameters according to Table 1 of the paper, the following changes are important:
- The relationship between <var>u</var><sup><var>r</var></sup> and <var>u</var><sup><var>r</var>'</sup> changes slightly with spin. The numbers given ensure <var>u</var><sup><var>r</var></sup>&nbsp;=&nbsp;0 at the camera center.
- `ray_factor = 1.0e-4` is the value used in the paper. Decreasing this from `5.0e-4` makes the spinning black hole computations significantly more expensive, taking about half a minute on 4 cores (with 2/3 of the time being geodesic integration).
- In the spinning cases (tests 1, 3, 4, and 5), we need to allow for some geodesics to takes as many as 32000 steps. Additionally, the Dormand&ndash;Prince error tolerances need to be tightened to prevent some rays (those passing closest to the horizon) from being catastrophically redirected. Without this change, a small group of pixels would be qualitatively wrong (seen best in plots of quantities like `image_length`).

The fluxes can be calculated via
```
for n in {1..5}; do scripts/calculate_flux.py output/formula_$n.npz -d 7.777870294666474e3; done
```
The results, compared with the ranges of fluxes reported in Table 2 of the paper, are given below:

| Test | Blacklight           | Paper abs. min. | Paper abs. max. | Paper rel. min. (%) | Paper rel. max. (%) |
|:----:|:-------------------- |:--------------- |:--------------- |:------------------- |:------------------- |
| 1    | 1.6601736148998525   | 1.6465          | 1.6694          | -0.824              | +0.556              |
| 2    | 1.4494208215277393   | 1.4360          | 1.4710          | -0.926              | +1.489              |
| 3    | 0.4463829707251422   | 0.4418          | 0.4508          | -1.027              | +0.990              |
| 4    | 0.273032013301086    | 0.2709          | 0.2763          | -0.78               | +1.20               |
| 5    | 0.025712802959368713 | 0.0254          | 0.0260          | -1.2                | +1.1                |

The images corresponding to Figure 2 of the paper (albeit with different colorbar maxima) can be generated via
```
for n in {1..5}; do scripts/plot_image.py output/formula_$n.npz plots/formula_$n.png -d 7.777870294666474e3 -c cubehelix; done
```
The should appear as follows:

- Test 1:

[<img src="images/formula_1.png" alt="image for formula test 1" width="50%">](images/formula_1.png)

- Test 2:

[<img src="images/formula_2.png" alt="image for formula test 2" width="50%">](images/formula_2.png)

- Test 3:

[<img src="images/formula_3.png" alt="image for formula test 3" width="50%">](images/formula_3.png)

- Test 4:

[<img src="images/formula_4.png" alt="image for formula test 4" width="50%">](images/formula_4.png)

- Test 5:

[<img src="images/formula_5.png" alt="image for formula test 5" width="50%">](images/formula_5.png)
