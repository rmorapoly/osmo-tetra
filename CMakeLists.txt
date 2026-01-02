cmake_minimum_required(VERSION 3.5)

project(osmo-tetra)

set(MAJOR_VERSION 0)
set(MINOR_VERSION 1)
set(PATCH_VERSION 0)
set(VERSION_STRING ${MAJOR_VERSION}.${MINOR_VERSION}.${PATCH_VERSION})
set(VERSION ${VERSION_STRING})

# Options
option(BUILD_TOOLS "Build command-line tools" ON)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)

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
find_package(PkgConfig REQUIRED)
pkg_check_modules(OSMOCORE REQUIRED libosmocore)

# Include directories
include_directories(
    ${CMAKE_SOURCE_DIR}/src
    ${OSMOCORE_INCLUDE_DIRS}
)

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
target_link_libraries(osmo-tetra-mac PRIVATE ${OSMOCORE_LIBRARIES})
target_compile_options(osmo-tetra-mac PRIVATE ${OSMOCORE_CFLAGS_OTHER})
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
        ${OSMOCORE_LIBRARIES}
    )
    target_compile_options(tetra-rx PRIVATE ${OSMOCORE_CFLAGS_OTHER})
    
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

