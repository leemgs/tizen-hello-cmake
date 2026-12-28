<p align="center">
  <img src="assets/repo-logo.svg" alt="tizen-hello-cmake logo" width="100%">
</p>

# tizen-hello-cmake

Minimal C++11 Hello World example with a CMake build and Tizen RPM packaging metadata.

## Build on a host

Requires CMake 3.10+ and a C++11 compiler.

```sh
mkdir -p build
cd build
cmake ..
cmake --build .
./hello
```

Or compile directly with a C++ compiler:

```sh
c++ -std=c++11 -Wall -Werror src/hello.cpp -o hello
./hello
```

Expected output: `Hello World`.

## Layout and packaging

- `src/hello.cpp`: standalone console program.
- `CMakeLists.txt`: builds `hello` and installs it in `bin/`.
- `packaging/hello.spec`: Tizen RPM example. Its build requires CMake and a C++ compiler; it does not depend on TensorFlow or ltrace.

The RPM build must be run in a compatible Tizen packaging environment with
the appropriate source archive and RPM macros.
