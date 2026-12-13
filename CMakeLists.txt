cmake_minimum_required (VERSION 3.12.0)
project (jo_clojure)

if(CMAKE_CXX_COMPILER_ID MATCHES "Clang" OR 
   CMAKE_CXX_COMPILER_ID MATCHES "AppleClang" OR
   CMAKE_CXX_COMPILER_ID MATCHES "GNU")
    add_compile_options(-fno-rtti)
endif()

set(CMAKE_CXX_STANDARD 23)

add_executable(jclj "jo_clojure.cpp")