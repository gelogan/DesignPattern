cmake_minimum_required(VERSION 3.10)
project(Visitor)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)


add_executable(Visitor_demo
    main.cpp
)

if(MSVC)
    target_compile_options(Visitor_demo PRIVATE /W4 /utf-8)
else()
    target_compile_options(Visitor_demo PRIVATE -Wall -Wextra -Wpedantic)
endif()
