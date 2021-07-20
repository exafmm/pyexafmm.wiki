# Numba's Threading Layer

Numba has three compatible threading layers (1) OpenMP (2) Intel's TBB (3) A generic cross platform implementation. By default it choses TBB for thread safety purposes. However, PyExaFMM relies on the OpenMP backend.

The problem we g


### Notes:
- LibTBB is not necessarily included with Ubuntu. Numba requires libtbb-dev too. Check whether TBB is configured correctly using `numba -s`