Blacklight is meant to be quick and easy to install, with essentially no dependencies or configuration required.

To download, simply clone this repository:

```
git clone https://github.com/c-white/blacklight.git
```

Change into the newly-created `blacklight/` directory:

```
cd blacklight
```

Now compile

```
make -j
```

If your machine has trouble compiling with too many processes, try `make -j 4` or `make`. The code is designed to be compiled with GCC using the C++17 standard, which should be available for GCC versions 5 and greater. The Intel compiler should also work, at least for versions 2021.1.2 and greater; use `make CXX=icpc`. If compilation fails due to unrecognized warnings ("g++: error: unrecognized command line option"), you can try deleting that option from the `Makefile`. Adding support for more compilers is [[work in progress]].

If all goes well, there should be an executable named `blacklight` inside `bin/`. The code is now ready to run.