# The Flutter tooling requires that developers have CMake 3.10 or later
# installed. You should not increase this version, as doing so will cause
# the plugin to fail to compile for some customers of the plugin.
cmake_minimum_required(VERSION 3.10)

project(r_lottie_library VERSION 0.0.1 LANGUAGES C)

add_library(r_lottie SHARED
  "r_lottie.c"
)

set_target_properties(r_lottie PROPERTIES
  PUBLIC_HEADER r_lottie.h
  OUTPUT_NAME "r_lottie"
)

target_compile_definitions(r_lottie PUBLIC DART_SHARED_LIB)

if (ANDROID)
  # Support Android 15 16k page size
  target_link_options(r_lottie PRIVATE "-Wl,-z,max-page-size=16384")
endif()
