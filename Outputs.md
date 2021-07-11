Blacklight currently supports 3 output types, as specified by the `output_format` parameter: .npz files, .npy. files, and raw data dumps.

In all cases, the primary data product is either a 2D array of unpolarized intensities or a 3D array of Stokes parameters, given in CGS units (erg s<sup>&minus;1</sup> cm<sup>&minus;2</sup> sr<sup>&minus;1</sup> Hz<sup>&minus;1</sup>). In the latter case the first index corresponds to Stokes <var>I</var>, <var>Q</var>, <var>U</var>, or <var>V</var>. The second to last index corresponds to the vertical coordinate, running from bottom to top; the last (contiguous) index runs from left to right. With this identification, cameras off the z-axis that are pointed at the black hole with `im_rot = 0.0` will have the +z-axis (the north spin axis for positive spins) project onto the up direction of the image.

### NumPy .npz outputs

The most complete output is selected with `output_format = npz`. This will write a single NumPy .npz file containing the main image array (key: `'image'`) and some minimal metadata.

If `output_params` is set to true, several additinoal singleton arrays will be included. `'image_width'` and `'image_frequency'` will contain the corresponding input file values, and `'mass_mun'` will be the black hole mass in solar masses.

If `output_camera` is set to true, a corresponding array detailing the camera will be included. For `im_camera = plane` this will be named `'image_position'`, with the third axis being the Cartesian Kerr&ndash;Schild coordinates <var>(t, x, y, z)</var> of the rays at the camera. For `image_camera = pinhole` this will be named `'image_direction'`, and it will contain the covariant momenta of the rays at the camera.

This output is currently only supported on little-endian machines.

### NumPy .npy outputs

If `output_format = npy` is chosen, the output file will by a NumPy .npy file. This format can only contain a single array, and so it will only include the pixel values.

This output is currently only supported on little-endian machines.

### Raw outputs

One can select `output_format = raw` to make a raw data dump of the intensity array. The file will contain the packed double-precision binary data in the endianness of the machine, with nothing else.

This is currently the only output format to work correctly on big-endian machines.