# Integrating osmo-tetra into SDRangel

This guide explains how to integrate osmo-tetra as a plugin in SDRangel.

## Step 1: Build osmo-tetra

First, build and install osmo-tetra:

```bash
cd D:\Repo\osmo-tetra
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=D:\Repo\osmo-tetra\install
cmake --build . --config Release
cmake --install . --config Release
```

## Step 2: Configure SDRangel to Find osmo-tetra

When configuring SDRangel, point it to your osmo-tetra installation:

```bash
cd D:\Repo\sdrangel2\build
cmake .. -DOSMO_TETRA_DIR=D:\Repo\osmo-tetra\install
```

The `FindOsmoTetra.cmake` module (already added to `sdrangel2/cmake/Modules/`) will locate the libraries.

## Step 3: Create a TETRA Plugin in SDRangel

You'll need to create a new channelrx plugin similar to `demoddsd`. Here's the structure:

```
plugins/channelrx/demodtetra/
├── CMakeLists.txt
├── tetrademod.cpp
├── tetrademod.h
├── tetrademodbaseband.cpp
├── tetrademodbaseband.h
├── tetrademodgui.cpp
├── tetrademodgui.h
├── tetrademodgui.ui
├── tetrademodplugin.cpp
├── tetrademodplugin.h
├── tetrademodsettings.cpp
├── tetrademodsettings.h
├── tetrademodsink.cpp
├── tetrademodsink.h
└── readme.md
```

## Step 4: Add Plugin to SDRangel Build System

1. **Add to plugins/channelrx/CMakeLists.txt:**

```cmake
if(ENABLE_CHANNELRX_DEMODTETRA AND OSMO_TETRA_FOUND)
    add_subdirectory(demodtetra)
else()
    message(STATUS "Not building demodtetra (ENABLE_CHANNELRX_DEMODTETRA=${ENABLE_CHANNELRX_DEMODTETRA} OSMO_TETRA_FOUND=${OSMO_TETRA_FOUND})")
endif()
```

2. **Add option to main CMakeLists.txt:**

```cmake
option(ENABLE_CHANNELRX_DEMODTETRA "Enable channelrx demodtetra plugin" ON)
```

3. **Find osmo-tetra in main CMakeLists.txt:**

```cmake
find_package(OsmoTetra)
```

## Step 5: Plugin CMakeLists.txt Template

```cmake
project(tetrademod)

set(tetrademod_SOURCES
    tetrademod.cpp
    tetrademodplugin.cpp
    tetrademodsettings.cpp
    tetrademodsink.cpp
    tetrademodbaseband.cpp
)

set(tetrademod_HEADERS
    tetrademod.h
    tetrademodplugin.h
    tetrademodsettings.h
    tetrademodsink.h
    tetrademodbaseband.h
)

include_directories(
    ${CMAKE_SOURCE_DIR}/swagger/sdrangel/code/qt5/client
    ${OSMO_TETRA_INCLUDE_DIR}
)

if(NOT SERVER_MODE)
    set(tetrademod_SOURCES
        ${tetrademod_SOURCES}
        tetrademodgui.cpp
        tetrademodgui.ui
    )
    set(tetrademod_HEADERS
        ${tetrademod_HEADERS}
        tetrademodgui.h
    )

    set(TARGET_NAME ${PLUGINS_PREFIX}demodtetra)
    set(TARGET_LIB "Qt::Widgets")
    set(TARGET_LIB_GUI "sdrgui")
    set(INSTALL_FOLDER ${INSTALL_PLUGINS_DIR})
else()
    set(TARGET_NAME ${PLUGINSSRV_PREFIX}demodtetrasrv)
    set(TARGET_LIB "")
    set(TARGET_LIB_GUI "")
    set(INSTALL_FOLDER ${INSTALL_PLUGINSSRV_DIR})
endif()

if(NOT Qt6_FOUND)
    add_library(${TARGET_NAME} ${tetrademod_SOURCES})
else()
    qt_add_plugin(${TARGET_NAME} CLASS_NAME TETRADemodPlugin ${tetrademod_SOURCES})
endif()

if(NOT BUILD_SHARED_LIBS)
    set_property(GLOBAL APPEND PROPERTY STATIC_PLUGINS_PROPERTY ${TARGET_NAME})
endif()

target_link_libraries(${TARGET_NAME} PRIVATE
    Qt::Core
    ${TARGET_LIB}
    sdrbase
    ${TARGET_LIB_GUI}
    ${OSMO_TETRA_LIBRARIES}
)

install(TARGETS ${TARGET_NAME} DESTINATION ${INSTALL_FOLDER})
```

## Step 6: Using osmo-tetra in Your Plugin

In your plugin code, include the headers:

```cpp
#include <osmo-tetra/tetra_common.h>
#include <phy/tetra_burst_sync.h>
#include <phy/tetra_burst.h>
#include <lower_mac/tetra_lower_mac.h>
```

Or if headers are in src directory:

```cpp
#include "tetra_common.h"
#include "phy/tetra_burst_sync.h"
#include "phy/tetra_burst.h"
```

Link against the libraries:
- `osmo-tetra-phy` for physical layer functions
- `osmo-tetra-mac` for MAC layer functions  
- `osmo-tetra-crypto` for cryptographic functions

## Notes

- The osmo-tetra library uses libosmocore, which must also be available
- Some functions may need adaptation for SDRangel's sample processing pipeline
- TETRA uses DQPSK modulation at 18k symbols/second
- The library expects input as unpacked bits (1 bit per byte)

## Example Integration Points

1. **Sample Processing**: Convert SDRangel's complex samples to TETRA symbols
2. **Burst Synchronization**: Use `tetra_burst_sync` to find and synchronize bursts
3. **Decoding**: Use `tetra_lower_mac` functions to decode MAC blocks
4. **Display**: Show decoded information in the plugin GUI



