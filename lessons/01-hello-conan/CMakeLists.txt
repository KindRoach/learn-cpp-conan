cmake_minimum_required(VERSION 3.25)
project(hello-conan CXX)

set(CMAKE_CXX_STANDARD 17)

# Generates compile_commands.json so clangd resolves Conan-installed headers
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# find_package works because conan_toolchain.cmake adds Conan's package dirs
# to CMAKE_PREFIX_PATH, which is where CMake looks for *Config.cmake files.
find_package(fmt REQUIRED)

add_executable(hello src/main.cpp)
target_link_libraries(hello PRIVATE fmt::fmt)
