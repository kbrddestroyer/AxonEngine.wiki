## Installing CMake

You can download CMake [here](https://cmake.org/download/) or install it with your system package manager. 

## Building project

### Installing dependencies 

We use **conan** as dependency manager. Conanfile can be found in `conan/` directory.
This step is required either you building manually, using CMake Preset, or your IDE toolchain.
```bash
cd conan
./install-deps Debug
./install-deps Release
```

### Manual build 

```bash
cmake -S . -B cmake-build -DCMAKE-TOOLCHAIN-FILE=conan/build/Debug/conan_toolchain.cmake
cd cmake-build
cmake --build .
```

### Using presets

> WIP

### IDE Configuration: CLion

> WIP

## Testing project

```bash
# Change directory to your build output directory
cd cmake-build/
ctest
```