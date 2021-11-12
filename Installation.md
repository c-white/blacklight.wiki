### Quick installation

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
make -j 4
```

This will create the standalone executable `bin/blacklight`, which can be moved anywhere. The code is now ready to run, and will not generally need to be recompiled.

### Compiling options

If your machine has trouble compiling in parallel, try simply `make`. Or use `make -j` if time is more limited than threads.

The default compiler is g++ from GCC. The Intel compiler can be used instead by adding `CXX=icpc` to the `make` command.

Blacklight is written in C++17. It is developed and tested on gcc 9.1.0 and icpc 2021.1.2, though somewhat older versions will probably work.  Adding support for more compilers is [[Work in Progress]].

If compilation fails due to unrecognized warnings ("g++: error: unrecognized command line option"), you can try deleting that option from the `Makefile`.
