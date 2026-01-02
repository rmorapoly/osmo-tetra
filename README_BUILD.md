# Building osmo-tetra with CMake

This document describes how to build osmo-tetra using CMake.

## Prerequisites

- CMake 3.5 or higher
- C compiler (GCC, Clang, or MSVC)
- libosmocore development libraries
- pkg-config (for finding libosmocore)

### Installing libosmocore

On Ubuntu/Debian:
```bash
sudo apt-get install libosmocore-dev pkg-config
```

On Fedora/RHEL:
```bash
sudo dnf install libosmocore-devel pkg-config
```

On Windows (MSYS2/MinGW):
```bash
pacman -S mingw-w64-x86_64-libosmocore
```

## Building

### Standard Build

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

### Installation

```bash
cmake --build . --target install
```

By default, this installs to `/usr/local` on Unix systems. To install to a custom location:

```bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install
cmake --build . --target install
```

### Build Options

- `BUILD_TOOLS` (default: ON): Build command-line tools (tetra-rx, conv_enc_test, etc.)
- `BUILD_SHARED_LIBS` (default: OFF): Build shared libraries instead of static

Example:
```bash
cmake .. -DBUILD_TOOLS=OFF -DBUILD_SHARED_LIBS=ON
```

## Integration with SDRangel

To use osmo-tetra in SDRangel:

1. Build and install osmo-tetra:
```bash
cd /path/to/osmo-tetra
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/install/osmo-tetra
cmake --build . --config Release
cmake --install . --config Release
```

2. Configure SDRangel to find osmo-tetra:
```bash
cd /path/to/sdrangel/build
cmake .. -DOSMO_TETRA_DIR=/opt/install/osmo-tetra
```

Or set the environment variable:
```bash
export OSMO_TETRA_DIR=/opt/install/osmo-tetra
cmake ..
```

## Libraries Created

The build creates three libraries:

- `libosmo-tetra-phy`: Physical layer (burst sync, encoding)
- `libosmo-tetra-mac`: MAC layer (convolutional coding, interleaving, Viterbi decoding)
- `libosmo-tetra-crypto`: Cryptographic functions (TEA1, TEA2, TEA3, etc.)

A convenience interface library `osmo-tetra` links all three together.

## Tools Built

When `BUILD_TOOLS=ON` (default), the following tools are built:

- `tetra-rx`: Main receiver program
- `conv_enc_test`: Convolutional encoder test
- `crc_test`: CRC test program
- `float_to_bits`: Convert float symbols to bits
- `tunctl`: TUN/TAP control utility

## Windows Notes

On Windows with MSVC, you may need to:

1. Install libosmocore for Windows (via vcpkg or MSYS2)
2. Set `OSMOCORE_DIR` if pkg-config is not available:
```bash
cmake .. -DOSMOCORE_DIR=C:/path/to/osmocore
```

Some Unix-specific features (like TUN/TAP) may not work on Windows.



