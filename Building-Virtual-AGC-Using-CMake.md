# Introduction

The "official" instructions on [the Virtual AGC download page](http://www.ibiblio.org/apollo/download.html) for building Virtual AGC from source don't currently cover one of the available alternatives, which is to use [CMake](https://cmake.org/).  For now, this wiki page will cover that topic.

The CMake build works on Windows, MacOS and Linux, at least with GCC and Clang.
Other platforms are also of interest, so please let us know if your system isn't handled by CMake.

# Build Instructions

from the top-level virtualagc/ directory:

```sh
cmake -B build
cmake --build build
```

optionally, run self-tests

```sh
ctest --test-dir build
```

optionally, install binary artifacts

```sh
cmake --install build
```

# Status

Not all target platforms and Virtual AGC components covered by the official instructions are necessarily covered by the CMake method.  Here's a list of what the CMake method provides:


