## Installing CMake

Unix:

```bash
apt install cmake
```

MacOS:

**Homebrew installation**
```bash
brew install cmake
```

Windows:

CMake can be installed via [Windows installer package](https://cmake.org/download/)

## Building project

**Automatic builds are triggered on push|pull-request to both main and release branches**

Building locally:

```bash
cmake -S . -B cmake-build
cmake --build cmake-build
```

## Testing project

```bash

# Change directory to your build output directory
cd cmake-build
ctest
```