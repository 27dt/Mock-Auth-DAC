# define project
cmake_minimum_required(VERSION 3.10)
project(Mock-Auth-DAC C)

# setting c17 standard
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

# define executable
add_executable(main src/main.c)
