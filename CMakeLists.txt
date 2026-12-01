cmake_minimum_required(VERSION 3.16)
project(sudoku-solver CXX)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(WEB_SHELL_FILE "" CACHE FILEPATH "Optional Emscripten shell file")

if(EMSCRIPTEN)
    set(CMAKE_EXECUTABLE_SUFFIX .html)
endif()

add_executable(sudoku-solver src/main.cpp)
target_include_directories(sudoku-solver PRIVATE include)

if(EMSCRIPTEN)
    target_link_options(sudoku-solver PRIVATE -sALLOW_MEMORY_GROWTH=1)
    if(WEB_SHELL_FILE)
        target_link_options(sudoku-solver PRIVATE --shell-file ${WEB_SHELL_FILE})
    endif()
endif()
