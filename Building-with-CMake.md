# Building project from sources

Currently, project supports cl, gcc and clang as compilers. It's tested on ubuntu, macos and windows on every push to
main branch. 

**Build result on main branch:**

[![CMake Build - Checks](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/build-checks.yml/badge.svg)](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/build-checks.yml)
[![Linux Build](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/linux-build.yml/badge.svg)](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/linux-build.yml)
[![MacOS Build](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/macos-build.yml/badge.svg)](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/macos-build.yml)
[![Windows Build](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/windows-build.yml/badge.svg)](https://github.com/kbrddestroyer/AxonEngine/actions/workflows/windows-build.yml)

## Installing build tools 

- CMake. You can download CMake [here](https://cmake.org/download/) or install it with your system package manager.
- Conan. Follow [this](https://docs.conan.io/2/installation.html) tutorial.

## Building project

### Installing dependencies

We use **conan** as package manager. `Conanfile` can be found in `conan/` subdirectory.
This step is required either you're building manually, using CMake Preset, or your IDE toolchain.

```bash
cd conan
./install-deps Debug    # Installs Debug versions of libraries
./install-deps Release  # Installs Release versions of libraries

# Or, if you prefer using conan command:

conan install . -s build_type="Debug" --build=missing --output-folder=build/Debug
conan install . -s build_type="Release" --build=missing --output-folder=build/Release
```

### Manual build

You can build project libraries, examples and tests using the following commands:

```bash
cmake -S . -B cmake-build -DCMAKE-TOOLCHAIN-FILE=conan/build/Debug/conan_toolchain.cmake
cd cmake-build
cmake --build .
```

### Using presets

Currently, preset usage is supported only under the Visual Studio. 

### IDE Configuration: CLion

> WIP

## Testing project

```bash
# Change directory to your build output directory
cd cmake-build/
ctest
```

Running those commands will result in all tests being executed, including performance tests. 