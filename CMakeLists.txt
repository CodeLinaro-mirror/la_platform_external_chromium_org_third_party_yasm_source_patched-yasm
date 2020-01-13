project(yasm)
cmake_minimum_required(VERSION 2.4)
if(COMMAND cmake_policy)
  cmake_policy(SET CMP0003 NEW)
endif(COMMAND cmake_policy)

# Clear out C Flags for this project, as our parent project has settings that
# will cause a lot of issues, clang finds a lot of issues so we will disable all
# erorrs.
set(CMAKE_C_FLAGS
    "-O0 -Wall -Wno-format-nonliteral -Wno-implicit-int-conversion -Wno-unused-function -Wno-unreachable-code-return -Wno-undef -Wno-shorten-64-to-32 -Wno-unused-parameter -Wno-documentation-unknown-command -Wno-sign-conversion -Wno-covered-switch-default -Wno-switch -Wno-extra-semi-stmt -Wno-unreachable-code-break -Wno-cast-align -Wno-switch-enum -Wno-documentation -Wno-unused-macros -Wno-unreachable-code-break"
)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
option(ENABLE_NLS "Enable message translations" OFF)
option(YASM_BUILD_TESTS "Enable building of tests" ON)
option(YASM_INSTALL "Enable install" OFF)

if(YASM_BUILD_TESTS)
  enable_testing()
endif(YASM_BUILD_TESTS)

if(UNIX)
  add_definitions("-DHAVE_UNISTD_H")
endif()
# Where to look first for cmake modules
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake/modules")
include(YasmMacros)
include(VersionGen)

# Default build type to debug if not set.
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE
      Debug
      CACHE
        STRING
        "Choose the type of build, options are: None Debug Release RelWithDebInfo MinSizeRel."
        FORCE)
endif(NOT CMAKE_BUILD_TYPE)

version_gen(PACKAGE_VERSION "${CMAKE_BINARY_DIR}/YASM-VERSION-FILE" "1.3.0")

set(PACKAGE_STRING "yasm ${PACKAGE_VERSION}")

include_directories(AFTER ${CMAKE_CURRENT_BINARY_DIR} ${yasm_SOURCE_DIR})

include(ConfigureChecks.cmake)

add_subdirectory(tools)
add_subdirectory(libyasm)
add_subdirectory(modules)
add_subdirectory(frontends)

if(YASM_INSTALL)
  install(FILES libyasm.h ${CMAKE_BINARY_DIR}/libyasm-stdint.h
          DESTINATION include)
endif()
