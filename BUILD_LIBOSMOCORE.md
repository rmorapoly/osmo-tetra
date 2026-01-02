# Building libosmocore for Windows with MSVC

Since libosmocore is not available in vcpkg, you need to build it from source or install it via MSYS2.

## Option 1: Install via MSYS2 (Easiest)

1. Install MSYS2 from https://www.msys2.org/
2. Open MSYS2 terminal and install libosmocore:
```bash
pacman -S mingw-w64-x86_64-libosmocore
```

3. Configure osmo-tetra:
```bash
cd D:\Repo\osmo-tetra\build
cmake .. -DOSMOCORE_DIR=C:/msys64/mingw64 -DCMAKE_INSTALL_PREFIX=D:\Repo\osmo-tetra\install
```

## Option 2: Build libosmocore from Source

### Using MSVC:

1. Clone libosmocore:
```bash
git clone https://gitea.osmocom.org/cellular-infrastructure/libosmocore.git
cd libosmocore
```

2. Build with CMake:
```bash
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=C:/libosmocore/install
cmake --build . --config Release
cmake --install . --config Release
```

3. Configure osmo-tetra:
```bash
cd D:\Repo\osmo-tetra\build
cmake .. -DOSMOCORE_DIR=C:/libosmocore/install -DCMAKE_INSTALL_PREFIX=D:\Repo\osmo-tetra\install
```

### Using MinGW (via MSYS2):

1. Install dependencies in MSYS2:
```bash
pacman -S base-devel git mingw-w64-x86_64-cmake mingw-w64-x86_64-gcc
```

2. Clone and build:
```bash
git clone https://gitea.osmocom.org/cellular-infrastructure/libosmocore.git
cd libosmocore
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/c/libosmocore/install
make -j4
make install
```

3. Configure osmo-tetra:
```bash
cd D:\Repo\osmo-tetra\build
cmake .. -DOSMOCORE_DIR=C:/libosmocore/install -DCMAKE_INSTALL_PREFIX=D:\Repo\osmo-tetra\install
```

## Option 3: Use Pre-built Binary

If you have libosmocore installed elsewhere, just point to it:
```bash
cmake .. -DOSMOCORE_DIR=C:/path/to/libosmocore
```

## Dependencies

libosmocore requires:
- libtalloc (usually comes with libosmocore)
- pkg-config (for build, not needed at runtime on Windows)

