# TODO1: Set the minimum required version of CMake to be 3.23
cmake_minimum_required(VERSION 3.23)

# TODO2: Create a project named Tutorial
project(Tutorial)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(Tutorial)
add_subdirectory(MathFunctions)