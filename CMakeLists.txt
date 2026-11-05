cmake_minimum_required(VERSION 3.20)

# Static MSVC runtime: the proxy loads into the game process, so avoid
# depending on a VC++ redistributable being installed.
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

project(dinput8_sdl_wrapper LANGUAGES CXX)

if(NOT WIN32)
  message(FATAL_ERROR "This project only builds for Windows.")
endif()
# The proxy DLL must match the bitness of the game exe it is loaded into.
# Use a 32-bit build for 32-bit games and a 64-bit build for 64-bit games.
# Use a separate build directory per architecture, e.g.
#   cmake -S . -B build32 -A Win32
#   cmake -S . -B build64 -A x64
if(CMAKE_SIZEOF_VOID_P EQUAL 8)
  message(STATUS "Building the 64-bit proxy (for 64-bit games only).")
else()
  message(STATUS "Building the 32-bit proxy (for 32-bit games only).")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ---------------------------------------------------------------------------
# SDL3
#   DINPUT8_FETCH_SDL3=OFF (default): link against the prebuilt SDL3 VC
#                                     development package (SDL3-VC) found in
#                                     DINPUT8_SDL3_DIR. SDL3.dll (matching
#                                     bitness) is copied next to dinput8.dll and
#                                     must be shipped with it.
#   DINPUT8_FETCH_SDL3=ON           : download SDL3 and link it statically,
#                                     producing a single dinput8.dll.
# ---------------------------------------------------------------------------
option(DINPUT8_FETCH_SDL3 "Download SDL3 and link it statically instead of using the SDL3-VC package" OFF)
set(DINPUT8_SDL3_DIR "${CMAKE_CURRENT_SOURCE_DIR}/ThirdParty/SDL3-VC" CACHE PATH
    "Root of the extracted SDL3 VC development package (contains cmake/, include/ and lib/)")
set(DINPUT8_SDL3_TAG "release-3.2.0" CACHE STRING
    "SDL3 git tag to fetch when DINPUT8_FETCH_SDL3=ON (any 3.2.x or newer release tag works)")

if(DINPUT8_FETCH_SDL3)
  include(FetchContent)
  set(SDL_SHARED OFF CACHE BOOL "" FORCE)
  set(SDL_STATIC ON  CACHE BOOL "" FORCE)
  set(SDL_TESTS OFF  CACHE BOOL "" FORCE)
  set(SDL_TEST_LIBRARY OFF CACHE BOOL "" FORCE)
  set(SDL_EXAMPLES OFF CACHE BOOL "" FORCE)
  set(SDL_INSTALL OFF CACHE BOOL "" FORCE)
  FetchContent_Declare(SDL3
    GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
    GIT_TAG        ${DINPUT8_SDL3_TAG}
    GIT_SHALLOW    TRUE)
  FetchContent_MakeAvailable(SDL3)
  set(DINPUT8_SDL_TARGET SDL3::SDL3-static)
else()
  if(EXISTS "${DINPUT8_SDL3_DIR}/cmake/SDL3Config.cmake")
    # Standard SDL3-VC layout: use its CMake package config.
    set(SDL3_DIR "${DINPUT8_SDL3_DIR}/cmake")
    find_package(SDL3 CONFIG REQUIRED)
  elseif(EXISTS "${DINPUT8_SDL3_DIR}/include/SDL3/SDL.h")
    # No CMake config shipped: import include/ and lib/<arch>/SDL3.{lib,dll} by hand.
    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
      set(_sdl_arch x64)
    else()
      set(_sdl_arch x86)
    endif()
    add_library(SDL3::SDL3 SHARED IMPORTED)
    set_target_properties(SDL3::SDL3 PROPERTIES
      IMPORTED_LOCATION "${DINPUT8_SDL3_DIR}/lib/${_sdl_arch}/SDL3.dll"
      IMPORTED_IMPLIB   "${DINPUT8_SDL3_DIR}/lib/${_sdl_arch}/SDL3.lib"
      INTERFACE_INCLUDE_DIRECTORIES "${DINPUT8_SDL3_DIR}/include")
  else()
    message(STATUS "SDL3-VC not found in ${DINPUT8_SDL3_DIR}; trying find_package(SDL3).")
    find_package(SDL3 CONFIG REQUIRED)
  endif()
  set(DINPUT8_SDL_TARGET SDL3::SDL3)
endif()

# ---------------------------------------------------------------------------
# The proxy
# ---------------------------------------------------------------------------
add_library(dinput8_sdl_wrapper SHARED
  src/dinput8_sdl3.cpp
  src/dinput8.def)

set_target_properties(dinput8_sdl_wrapper PROPERTIES
  PREFIX ""
  OUTPUT_NAME "dinput8")

target_compile_definitions(dinput8_sdl_wrapper PRIVATE
  NOMINMAX
  _CRT_SECURE_NO_WARNINGS)

# dxguid provides the IID_/GUID_ constants. We deliberately do NOT link
# dinput8.lib: the real DLL is loaded manually from the system directory.
target_link_libraries(dinput8_sdl_wrapper PRIVATE ${DINPUT8_SDL_TARGET} dxguid)

if(MSVC)
  target_compile_options(dinput8_sdl_wrapper PRIVATE /W3)
else()
  target_link_options(dinput8_sdl_wrapper PRIVATE
    -static -static-libgcc -static-libstdc++ -Wl,--kill-at)
endif()

# Optional: copy the DLL straight into the game folder after each build.
#   cmake -DDINPUT8_INSTALL_DIR="C:/Games/MyGame" ...
set(DINPUT8_INSTALL_DIR "" CACHE PATH "If set, copy dinput8.dll here after building")
if(DINPUT8_INSTALL_DIR)
  add_custom_command(TARGET dinput8_sdl_wrapper POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
            $<TARGET_FILE:dinput8_sdl_wrapper> "${DINPUT8_INSTALL_DIR}")
endif()

# ---------------------------------------------------------------------------
# Copy runtime files next to the built dinput8.dll (e.g. build/Release/)
# ---------------------------------------------------------------------------
# Config file shipped with the proxy. Expected next to this CMakeLists.txt;
# override with -DDINPUT8_INI_FILE=path/to/file.ini
set(DINPUT8_INI_FILE "${CMAKE_CURRENT_SOURCE_DIR}/dinput8_sdl.ini" CACHE FILEPATH
    "Config file copied next to dinput8.dll after building")
if(EXISTS "${DINPUT8_INI_FILE}")
  add_custom_command(TARGET dinput8_sdl_wrapper POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${DINPUT8_INI_FILE}" "$<TARGET_FILE_DIR:dinput8_sdl_wrapper>")
else()
  message(WARNING "Config file not found, it will not be copied: ${DINPUT8_INI_FILE}")
endif()

# SDL3.dll only exists when SDL3 is used as a shared library (the default,
# DINPUT8_FETCH_SDL3=OFF). With the static build it is linked into
# dinput8.dll and there is nothing to copy.
if(NOT DINPUT8_FETCH_SDL3)
  add_custom_command(TARGET dinput8_sdl_wrapper POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:SDL3::SDL3>" "$<TARGET_FILE_DIR:dinput8_sdl_wrapper>")
endif()