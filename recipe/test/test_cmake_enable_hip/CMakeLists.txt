cmake_minimum_required(VERSION 3.16)

project(TestHipLanguage NONE)

if(NOT DEFINED CMAKE_HIP_ARCHITECTURES)
  set(CMAKE_HIP_ARCHITECTURES "gfx942")
endif()

enable_language(HIP)

if(NOT CMAKE_HIP_COMPILER_ID STREQUAL "Clang")
  message(FATAL_ERROR "Expected CMAKE_HIP_COMPILER_ID to be Clang, got '${CMAKE_HIP_COMPILER_ID}'")
endif()

add_executable(hip_smoke_test main_hip_smoke_test.hip)

# Verify .cpp files marked LANGUAGE HIP receive -x hip (fails if compiler ID is unknown)
configure_file(main_hip_smoke_test.hip "${CMAKE_CURRENT_BINARY_DIR}/main_hip_smoke_test.cpp" COPYONLY)
set_source_files_properties("${CMAKE_CURRENT_BINARY_DIR}/main_hip_smoke_test.cpp" PROPERTIES LANGUAGE HIP)
add_executable(hip_cpp_smoke_test "${CMAKE_CURRENT_BINARY_DIR}/main_hip_smoke_test.cpp")
