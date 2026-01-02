cmake_minimum_required(VERSION 3.5)

# Check if we should build libosmocore as external dependency
option(BUILD_LIBOSMOCORE "Build libosmocore from source if not found" ON)

project(osmo-tetra)

set(MAJOR_VERSION 0)
set(MINOR_VERSION 1)
set(PATCH_VERSION 0)
set(VERSION_STRING ${MAJOR_VERSION}.${MINOR_VERSION}.${PATCH_VERSION})
set(VERSION ${VERSION_STRING})

# Options
option(BUILD_TOOLS "Build command-line tools" ON)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
option(BUILD_LIBOSMOCORE "Build libosmocore from source if not found" ON)

# Use C99 standard
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Compiler flags
if(MSVC)
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} /W4")
    add_definitions(-D_CRT_SECURE_NO_WARNINGS)
    # MSVC doesn't support C99 by default, use C11
    set(CMAKE_C_STANDARD 11)
    # Add Windows compatibility defines
    add_definitions(-D_CRT_NONSTDC_NO_DEPRECATE)
else()
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wextra -O3")
endif()

# Find dependencies
# Check for vcpkg toolchain (should be set before project() but we check here too)
if(WIN32 AND NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    if(EXISTS "C:/vcpkg/scripts/buildsystems/vcpkg.cmake")
        set(CMAKE_TOOLCHAIN_FILE "C:/vcpkg/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")
        message(STATUS "Using vcpkg toolchain from C:/vcpkg")
    elseif(DEFINED ENV{VCPKG_ROOT} AND EXISTS "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake")
        set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")
        message(STATUS "Using vcpkg toolchain from $ENV{VCPKG_ROOT}")
    endif()
endif()

if(WIN32)
    # On Windows, try to find libosmocore
    # First check vcpkg locations
    set(VCPKG_ROOT "")
    if(EXISTS "C:/vcpkg/installed")
        set(VCPKG_ROOT "C:/vcpkg")
        message(STATUS "Found vcpkg at C:/vcpkg")
    elseif(DEFINED ENV{VCPKG_ROOT})
        set(VCPKG_ROOT "$ENV{VCPKG_ROOT}")
        message(STATUS "Found vcpkg at $ENV{VCPKG_ROOT}")
    endif()
    
    if(VCPKG_ROOT)
        message(STATUS "Searching for libosmocore in vcpkg...")
        # Try x64-windows first (most common for MSVC)
        find_path(OSMOCORE_INCLUDE_DIR
            NAMES osmocom/core/utils.h
            PATHS "${VCPKG_ROOT}/installed/x64-windows/include"
                  "${VCPKG_ROOT}/installed/x86-windows/include"
                  "${VCPKG_ROOT}/installed/x64-windows-static/include"
                  "${VCPKG_ROOT}/installed/x86-windows-static/include"
            NO_DEFAULT_PATH
        )
        
        if(OSMOCORE_INCLUDE_DIR)
            message(STATUS "Found libosmocore include: ${OSMOCORE_INCLUDE_DIR}")
        else()
            message(STATUS "libosmocore include not found in vcpkg")
        endif()
        
        find_library(OSMOCORE_LIBRARIES
            NAMES osmocore libosmocore
            PATHS "${VCPKG_ROOT}/installed/x64-windows/lib"
                  "${VCPKG_ROOT}/installed/x86-windows/lib"
                  "${VCPKG_ROOT}/installed/x64-windows-static/lib"
                  "${VCPKG_ROOT}/installed/x86-windows-static/lib"
            NO_DEFAULT_PATH
        )
        
        if(OSMOCORE_LIBRARIES)
            message(STATUS "Found libosmocore library: ${OSMOCORE_LIBRARIES}")
        else()
            message(STATUS "libosmocore library not found in vcpkg")
        endif()
    endif()
    
    # If not found in vcpkg, try other common locations
    if(NOT OSMOCORE_INCLUDE_DIR)
        message(STATUS "Searching for libosmocore in other locations...")
        find_path(OSMOCORE_INCLUDE_DIR
            NAMES osmocom/core/utils.h
            HINTS ${OSMOCORE_DIR}/include
                  ${OSMOCORE_DIR}
            PATHS "C:/msys64/mingw64/include"
                  "C:/msys64/usr/include"
        )
    endif()
    
    if(NOT OSMOCORE_LIBRARIES)
        find_library(OSMOCORE_LIBRARIES
            NAMES osmocore libosmocore
            HINTS ${OSMOCORE_DIR}/lib
                  ${OSMOCORE_DIR}
            PATHS "C:/msys64/mingw64/lib"
                  "C:/msys64/usr/lib"
        )
    endif()
    
    if(OSMOCORE_INCLUDE_DIR AND OSMOCORE_LIBRARIES)
        set(OSMOCORE_FOUND TRUE)
        set(OSMOCORE_CFLAGS_OTHER "")
        message(STATUS "Found libosmocore: ${OSMOCORE_INCLUDE_DIR}, ${OSMOCORE_LIBRARIES}")
    else()
        set(OSMOCORE_FOUND FALSE)
        message(WARNING "")
        message(WARNING "================================================")
        message(WARNING "libosmocore is required but not found!")
        message(WARNING "================================================")
        message(WARNING "")
        message(STATUS "Options to get libosmocore:")
        message(STATUS "")
        message(STATUS "Option 1: Install via MSYS2 (recommended for Windows)")
        message(STATUS "  pacman -S mingw-w64-x86_64-libosmocore")
        message(STATUS "  Then set: cmake .. -DOSMOCORE_DIR=C:/msys64/mingw64")
        message(STATUS "")
        message(STATUS "Option 2: Build from source")
        message(STATUS "  git clone https://gitea.osmocom.org/cellular-infrastructure/libosmocore.git")
        message(STATUS "  Build and install, then set OSMOCORE_DIR")
        message(STATUS "")
        message(STATUS "Option 3: Point to existing installation")
        message(STATUS "  cmake .. -DOSMOCORE_DIR=C:/path/to/libosmocore")
        message(STATUS "")
        if(VCPKG_ROOT)
            message(STATUS "Note: libosmocore is NOT available in vcpkg")
            message(STATUS "Checked vcpkg at: ${VCPKG_ROOT}")
        endif()
        message(STATUS "")
    endif()
else()
    # On Unix-like systems, use pkg-config
    find_package(PkgConfig)
    if(PKG_CONFIG_FOUND)
        pkg_check_modules(OSMOCORE libosmocore)
        if(NOT OSMOCORE_FOUND)
            message(WARNING "libosmocore not found via pkg-config. You may need to install libosmocore-dev")
        endif()
    else()
        message(WARNING "PkgConfig not found. Trying manual search for libosmocore...")
        find_path(OSMOCORE_INCLUDE_DIR
            NAMES osmocom/core/utils.h
            PATHS /usr/include
                  /usr/local/include
        )
        find_library(OSMOCORE_LIBRARIES
            NAMES osmocore
            PATHS /usr/lib
                  /usr/local/lib
        )
        if(OSMOCORE_INCLUDE_DIR AND OSMOCORE_LIBRARIES)
            set(OSMOCORE_FOUND TRUE)
            set(OSMOCORE_CFLAGS_OTHER "")
        endif()
    endif()
endif()

# If not found and BUILD_LIBOSMOCORE is enabled, build it from source
if(NOT OSMOCORE_FOUND AND BUILD_LIBOSMOCORE)
    message(STATUS "libosmocore not found. Attempting to build from source...")
    
    if(WIN32 AND MSVC)
        # On Windows with MSVC, libosmocore uses autotools which doesn't work with MSVC
        # We need to use MSYS2/MinGW to build it, or the user needs to install it separately
        message(WARNING "")
        message(WARNING "================================================")
        message(WARNING "libosmocore uses autotools and cannot be built")
        message(WARNING "directly with MSVC. You have two options:")
        message(WARNING "")
        message(WARNING "Option 1: Install via MSYS2 (recommended)")
        message(WARNING "  pacman -S mingw-w64-x86_64-libosmocore")
        message(WARNING "  Then set: cmake .. -DOSMOCORE_DIR=C:/msys64/mingw64")
        message(WARNING "")
        message(WARNING "Option 2: Disable automatic build")
        message(WARNING "  cmake .. -DBUILD_LIBOSMOCORE=OFF -DOSMOCORE_DIR=<path>")
        message(WARNING "================================================")
        message(WARNING "")
        set(BUILD_LIBOSMOCORE OFF)
    else()
        # On Unix-like systems or MinGW, use autotools
        include(ExternalProject)
        
        # Set up build directories
        set(EXTERNAL_BUILD_DIR "${CMAKE_BINARY_DIR}/external")
        set(LIBOSMOCORE_BUILD_DIR "${EXTERNAL_BUILD_DIR}/libosmocore")
        set(LIBOSMOCORE_INSTALL_DIR "${CMAKE_BINARY_DIR}/libosmocore-install")
        
        # Build libosmocore using autotools
        ExternalProject_Add(libosmocore
            GIT_REPOSITORY https://gitea.osmocom.org/cellular-infrastructure/libosmocore.git
            GIT_TAG master
            PREFIX "${LIBOSMOCORE_BUILD_DIR}"
            CONFIGURE_COMMAND <SOURCE_DIR>/configure
                --prefix=<INSTALL_DIR>
                --enable-shared
                --disable-static
                CC=${CMAKE_C_COMPILER}
            BUILD_COMMAND ${CMAKE_MAKE_PROGRAM}
            INSTALL_COMMAND ${CMAKE_MAKE_PROGRAM} install
            BUILD_IN_SOURCE 0
        )
        
        ExternalProject_Get_Property(libosmocore install_dir)
        
        if(WIN32)
            # MinGW build
            set(LIBOSMOCORE_LIBRARY "${install_dir}/lib/libosmocore.dll.a")
            set(LIBOSMOCORE_DLL "${install_dir}/bin/libosmocore-2.dll")
        else()
            # Unix build
            set(LIBOSMOCORE_LIBRARY "${install_dir}/lib/libosmocore.so")
        endif()
        
        set(OSMOCORE_FOUND TRUE)
        set(OSMOCORE_INCLUDE_DIR "${install_dir}/include" CACHE INTERNAL "")
        set(OSMOCORE_LIBRARIES "${LIBOSMOCORE_LIBRARY}" CACHE INTERNAL "")
        set(OSMOCORE_CFLAGS_OTHER "")
        set(OSMOCORE_EXTERNAL ON CACHE INTERNAL "")
        
        message(STATUS "Will build libosmocore from source using autotools")
        message(STATUS "  Install dir: ${install_dir}")
        message(STATUS "  Library: ${OSMOCORE_LIBRARIES}")
        
        # Make osmo-tetra depend on libosmocore
        set(OSMOCORE_DEPENDS libosmocore)
    endif()
endif()

if(NOT OSMOCORE_FOUND)
    message(FATAL_ERROR "libosmocore is required but not found. Please install libosmocore or set OSMOCORE_DIR.")
endif()

# Include directories
include_directories(
    ${CMAKE_SOURCE_DIR}/src
)

if(OSMOCORE_INCLUDE_DIRS)
    include_directories(${OSMOCORE_INCLUDE_DIRS})
elseif(OSMOCORE_INCLUDE_DIR)
    include_directories(${OSMOCORE_INCLUDE_DIR})
endif()

# Source files for PHY library
set(TETRA_PHY_SOURCES
    src/phy/tetra_burst_sync.c
    src/phy/tetra_burst.c
)

# Source files for MAC library
set(TETRA_MAC_SOURCES
    src/lower_mac/tetra_conv_enc.c
    src/lower_mac/tch_reordering.c
    src/tetra_tdma.c
    src/lower_mac/tetra_scramb.c
    src/lower_mac/tetra_rm3014.c
    src/lower_mac/tetra_interleave.c
    src/lower_mac/crc_simple.c
    src/tetra_common.c
    src/lower_mac/viterbi.c
    src/lower_mac/viterbi_cch.c
    src/lower_mac/viterbi_tch.c
    src/lower_mac/tetra_lower_mac.c
    src/tetra_upper_mac.c
    src/tetra_mac_pdu.c
    src/tetra_llc_pdu.c
    src/tetra_llc.c
    src/tetra_mle_pdu.c
    src/tetra_mle.c
    src/tetra_mm_pdu.c
    src/tetra_cmce_pdu.c
    src/tetra_sndcp_pdu.c
    src/tetra_gsmtap.c
    src/tuntap.c
)

# Source files for Crypto library
set(TETRA_CRYPTO_SOURCES
    src/crypto/tea1.c
    src/crypto/tea2.c
    src/crypto/tea3.c
    src/crypto/hurdle.c
    src/crypto/taa1.c
    src/crypto/tetra_crypto.c
)

# Header files
set(TETRA_PHY_HEADERS
    src/phy/tetra_burst_sync.h
    src/phy/tetra_burst.h
)

set(TETRA_MAC_HEADERS
    src/tetra_common.h
    src/tetra_tdma.h
    src/tetra_upper_mac.h
    src/tetra_mac_pdu.h
    src/tetra_llc_pdu.h
    src/tetra_llc.h
    src/tetra_mle_pdu.h
    src/tetra_mle.h
    src/tetra_mm_pdu.h
    src/tetra_cmce_pdu.h
    src/tetra_sndcp_pdu.h
    src/tetra_gsmtap.h
    src/tetra_prim.h
    src/tuntap.h
    src/lower_mac/tetra_conv_enc.h
    src/lower_mac/tetra_interleave.h
    src/lower_mac/tetra_rm3014.h
    src/lower_mac/tetra_scramb.h
    src/lower_mac/crc_simple.h
    src/lower_mac/viterbi.h
    src/lower_mac/viterbi_cch.h
    src/lower_mac/viterbi_tch.h
)

set(TETRA_CRYPTO_HEADERS
    src/crypto/tetra_crypto.h
    src/crypto/tea1.h
    src/crypto/tea2.h
    src/crypto/tea3.h
    src/crypto/hurdle.h
    src/crypto/taa1.h
)

# Build PHY library
add_library(osmo-tetra-phy ${TETRA_PHY_SOURCES})
target_include_directories(osmo-tetra-phy PUBLIC
    $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/src>
    $<INSTALL_INTERFACE:include>
)
set_target_properties(osmo-tetra-phy PROPERTIES
    VERSION ${VERSION}
    SOVERSION ${MAJOR_VERSION}
)

# Build MAC library
add_library(osmo-tetra-mac ${TETRA_MAC_SOURCES})
target_include_directories(osmo-tetra-mac PUBLIC
    $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/src>
    $<INSTALL_INTERFACE:include>
)
if(OSMOCORE_LIBRARIES)
    target_link_libraries(osmo-tetra-mac PRIVATE ${OSMOCORE_LIBRARIES})
endif()
if(OSMOCORE_CFLAGS_OTHER)
    target_compile_options(osmo-tetra-mac PRIVATE ${OSMOCORE_CFLAGS_OTHER})
endif()
set_target_properties(osmo-tetra-mac PROPERTIES
    VERSION ${VERSION}
    SOVERSION ${MAJOR_VERSION}
)

# Build Crypto library
add_library(osmo-tetra-crypto ${TETRA_CRYPTO_SOURCES})
target_include_directories(osmo-tetra-crypto PUBLIC
    $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/src>
    $<INSTALL_INTERFACE:include>
)
set_target_properties(osmo-tetra-crypto PROPERTIES
    VERSION ${VERSION}
    SOVERSION ${MAJOR_VERSION}
)

# Combined library (for convenience)
add_library(osmo-tetra INTERFACE)
target_link_libraries(osmo-tetra INTERFACE
    osmo-tetra-phy
    osmo-tetra-mac
    osmo-tetra-crypto
)

# Build tools if requested (only on Unix-like systems, tools use getopt/unistd)
if(BUILD_TOOLS AND NOT WIN32)
    # float_to_bits
    add_executable(float_to_bits src/float_to_bits.c)
    
    # crc_test
    add_executable(crc_test src/crc_test.c)
    target_link_libraries(crc_test osmo-tetra-mac)
    
    # tetra-rx
    add_executable(tetra-rx src/tetra-rx.c)
    target_link_libraries(tetra-rx 
        osmo-tetra-phy 
        osmo-tetra-mac 
        osmo-tetra-crypto
    )
    if(OSMOCORE_LIBRARIES)
        target_link_libraries(tetra-rx PRIVATE ${OSMOCORE_LIBRARIES})
    endif()
    if(OSMOCORE_CFLAGS_OTHER)
        target_compile_options(tetra-rx PRIVATE ${OSMOCORE_CFLAGS_OTHER})
    endif()
    if(OSMOCORE_EXTERNAL AND DEFINED OSMOCORE_DEPENDS)
        add_dependencies(tetra-rx ${OSMOCORE_DEPENDS})
    endif()
    
    # conv_enc_test
    add_executable(conv_enc_test src/conv_enc_test.c src/testpdu.c)
    target_link_libraries(conv_enc_test 
        osmo-tetra-phy 
        osmo-tetra-mac
    )
    
    # tunctl (TUN/TAP only works on Unix)
    add_executable(tunctl src/tunctl.c)
elseif(BUILD_TOOLS AND WIN32)
    message(STATUS "Skipping tools build on Windows (require Unix-specific features)")
endif()

# Installation
include(GNUInstallDirs)

install(TARGETS osmo-tetra-phy osmo-tetra-mac osmo-tetra-crypto osmo-tetra
    EXPORT osmo-tetra-targets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

if(BUILD_TOOLS)
    install(TARGETS float_to_bits crc_test tetra-rx conv_enc_test tunctl
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )
endif()

# Install headers
install(FILES ${TETRA_PHY_HEADERS}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/osmo-tetra/phy
)

install(FILES ${TETRA_MAC_HEADERS}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/osmo-tetra
)

install(FILES ${TETRA_CRYPTO_HEADERS}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/osmo-tetra/crypto
)

# Install export targets
install(EXPORT osmo-tetra-targets
    FILE osmo-tetra-targets.cmake
    NAMESPACE osmo-tetra::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/osmo-tetra
)

# Create config file for find_package
include(CMakePackageConfigHelpers)
write_basic_package_version_file(
    osmo-tetra-config-version.cmake
    VERSION ${VERSION}
    COMPATIBILITY SameMajorVersion
)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/osmo-tetra-config.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/osmo-tetra-config.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/osmo-tetra
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/osmo-tetra-config.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/osmo-tetra-config-version.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/osmo-tetra
)

