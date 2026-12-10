cmake_minimum_required(VERSION 3.22)

set(PROJECT cpp_utils)

project(${PROJECT} VERSION 1.1.14 LANGUAGES CXX)

option(${PROJECT}_BUILD_SHARED_LIBS "Enable compilation of shared libraries" OFF)
option(ENABLE_TESTING "Enable Test Builds" OFF)
option(ENABLE_FUZZING "Enable Fuzzing Builds" OFF)
option(ENABLE_BENCHMARKS "Enable building of benchmarks" OFF)

# Download CPM
include(cmake/CpmDownload.cmake)

include(cmake/StandardProjectSettings.cmake)
include(cmake/PreventInSourceBuilds.cmake)

# Link this 'library' to set the c++ standard / compile-time options requested
add_library(${PROJECT}_options INTERFACE)

if(MSVC)
    target_compile_options(${PROJECT}_options INTERFACE /std:c++latest)
    target_compile_options(${PROJECT}_options INTERFACE /bigobj)
else()
    target_compile_features(${PROJECT}_options INTERFACE cxx_std_26)
endif()

# add_compile_options("-fconcepts-diagnostics-depth=2")

if(CMAKE_CXX_COMPILER_ID MATCHES ".*Clang")
    option(ENABLE_BUILD_WITH_TIME_TRACE "Enable -ftime-trace to generate time tracing .json files on clang" OFF)
    if(ENABLE_BUILD_WITH_TIME_TRACE)
        target_compile_options(project_options INTERFACE -ftime-trace)
    endif()
endif()

# Link this 'library' to use the warnings specified in CompilerWarnings.cmake
add_library(${PROJECT}_warnings INTERFACE)

# enable cache system
# include(cmake/Cache.cmake)

# standard compiler warnings
include(cmake/CompilerWarnings.cmake)
set_project_warnings(${PROJECT}_warnings)

# sanitizer options if supported by compiler
include(cmake/Sanitizers.cmake)
enable_sanitizers(${PROJECT}_options)

# enable doxygen
# include(cmake/Doxygen.cmake)
# enable_doxygen()

# allow for static analysis options
include(cmake/StaticAnalyzers.cmake)

if(CMAKE_PROJECT_NAME STREQUAL PROJECT_NAME AND ENABLE_TESTING)
    set(${PROJECT}_BUILD_TESTS ON)
    enable_testing()
    include(cmake/GtestDownload.cmake)
    include(GoogleTest)
else()
    set(${PROJECT}_BUILD_TESTS OFF)
endif()

add_subdirectory(cpp_utils)
