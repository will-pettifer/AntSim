cmake_minimum_required(VERSION 3.22)
project(AntSim LANGUAGES CXX)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(FetchContent)
FetchContent_Declare(SFML
    GIT_REPOSITORY https://github.com/SFML/SFML.git
    GIT_TAG 3.0.1
    GIT_SHALLOW ON
    EXCLUDE_FROM_ALL
    SYSTEM)
FetchContent_MakeAvailable(SFML)

find_package(OpenMP REQUIRED)

add_executable(AntSim
    src/main.cpp
    src/Ant.cpp
    src/Food.cpp
    src/Helpers.cpp
    src/Marker.cpp
    src/Random.cpp
    src/Scene.cpp
    src/Sensor.cpp
    src/Timer.cpp)

target_compile_features(AntSim PRIVATE cxx_std_17)
target_link_libraries(AntSim PRIVATE SFML::Graphics OpenMP::OpenMP_CXX)
if(MINGW)
    target_link_options(AntSim PRIVATE -static)
endif()
