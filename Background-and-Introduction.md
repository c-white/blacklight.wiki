### Why use Blacklight?

Blacklight is a tool for performing ray-tracing calculations in the curved spacetime near a black hole. It is designed primarily for generating optically thin synchrotron images from GRMHD simulations made with Athena++.

While a number of GRMHD ray-tracing codes are already available, none of them currently work directly with Athena++ outputs. Moreover, only some of them are designed to work with mesh refinement in the simulation dumps or with Cartesian Kerr&ndash;Schild (as opposed to spherical Kerr&ndash;Schild or Boyer&ndash;Lindquist) coordinates, both of which Athena++ can employ and Blacklight can handle.

### Code features

Blacklight is designed with the idea that ray tracing enables far more than just monochromatic intensity maps. It can certainly create those, along with polarization maps, but it can do much more, including:
- Report the geometric properties of rays, such as path length and photon travel time;
- Report the radiation-based properties of rays, such as total emission and optical depth;
- Use rays and radiation to project simulation variables, such as density or temperature, into a 2D image in a variety of ways;
- Use rays and transparent false colors to create renderings of the data (useful for connecting underlying properties in 3D to image features in 2D);
- Make "true-color" images, rather than the standard orange intensity maps, which are useful for outreach and for engaging a broader audience with the science.

The code has a number of advanced features that are becoming more widespread and necessary in the field, including:
- Slow-light calculations using many closely spaced simulation dumps,
- Adaptive ray tracing for efficiently obtaining high-resolution information where needed,
- Nonthermal distribution functions,
- Support for two-temperature simulation data.

In anticipation of a wide variety of needs, the code tries to give users flexibility in choosing the most suitable algorithms without having to modify any source code. For example, users have options to specify:
- What type of camera (plane-parallel or pinhole) to model;
- Camera velocity and direction, in addition to position;
- The integration algorithm for geodesics, as well as its tolerances;
- To what extent interpolation is done when mapping simulation data onto rays;
- A number of ways in which parts of the domain can be excised.

Blacklight employs shared-memory parallelism on CPUs. While a single instance cannot make use of multiple nodes, it can efficiently utilize all available cores on a node to perform calculations.

### Philosophy

Blacklight is intended to be a resource that enables science for anyone who would like to use it. As such, the code is public. In fact, copyright is relinquished, not that algorithms, mathematics, physics, or any useful feature of a scientific code can be copyrighted in the first place. The source code is placed into the public domain. This includes all parts of the main repository and the wiki.

While the code is freely available, no strings attached, Blacklight is not fully an "open-source" project in the sense of seeking contributions from many developers. Requests and bug reports are certainly welcome, but one of the guiding principles of this code is that it stay focused and coherent, with quality control seldom found in large scientific projects. All too often such codes become bloated with undocumented or unsupported features for which no one has clear responsibility and that negatively impact users' experience.

Blacklight values accuracy, reliability, code readability, and performance, in roughly that order.
