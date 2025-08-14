
cmake_minimum_required(VERSION 3.10)
project(Homework0_basic_array)
include_directories(include)
aux_source_directory(src SRC_LIST)
add_executable(homework0_basic_array ${SRC_LIST})
