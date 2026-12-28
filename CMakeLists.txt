cmake_minimum_required(VERSION 3.10)
project(hello LANGUAGES CXX)

add_executable(hello src/hello.cpp)
target_compile_features(hello PRIVATE cxx_std_11)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(hello PRIVATE -Wall -Werror)
endif()
install(TARGETS hello DESTINATION bin)
