After [[Installation]], the directory where Blacklight is located will contain `bin/blacklight`. This is a standalone executable: it can be moved anywhere, and it can be called from anywhere. In the examples documented here, we will assume that it is kept in place and that the current directory is the top-level Blacklight directory.

Blacklight does not need to be recompiled to change its behavior. A single input file allows the user to control all aspects of the code at run time. See [[Inputs]] for a list of options.

To run the code, supply it with the name of an input file on the command line. For example,
```
bin/blacklight input/example.input
```
If successful, the code will print a short summary breaking down the wall time into various operations. Otherwise it will attempt to print an informative error message.

Upon successful completion, Blacklight will (over)write the file specified via the `output_file` variable in the input file. No other files will be modified unless checkpoints are enabled. See [[Outputs]] for a description of what may be contained in the main output file. For convenience, the code repository sets up an `output/` directory where all the included examples place their outputs. Files placed here are ignored by version control.

A number of Python scripts are included in `scripts/`, mostly designed to facilitate quick analysis and plotting of results. See [[Analysis and Visualization]] for details.
