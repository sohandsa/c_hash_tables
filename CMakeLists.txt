cmake_minimum_required(VERSION 3.10)

project(c_hash_tables C)

# Set C standard
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
# Add include directory
include_directories(${PROJECT_SOURCE_DIR}/include)

# Collect all source files
file(GLOB SRC_FILES ${PROJECT_SOURCE_DIR}/src/*.c)
# Create executable
add_executable(c_hash_tables ${SRC_FILES})# Optional compiler warnings (recommended for dev)
target_compile_definitions(c_hash_tables PRIVATE _POSIX_C_SOURCE=200809L)
target_compile_options(c_hash_tables PRIVATE -Wall -Wextra -Wpedantic -O2)
