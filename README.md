# Sudoku solver

A sudoku generator and solver in C++ (2018). It keeps the candidates of
every cell and fills in values with simple rules: a single candidate, a
value that fits only one cell of a row, column or box, and the "double
rule" (a value that can only go in two cells of a box, on the same row or
column, is removed from the rest of that row or column). It generates a
board by starting from a full board and removing values in random order,
each only if the cell can still be filled in again by the rules.

    sudoku-solver                 # generate a board (the default)
    sudoku-solver -s -d 0930060.. # solve 81 digits, 0 for an empty cell
    sudoku-solver --raw / --json  # print as numbers or as json
    sudoku-solver -h              # help

## Building

With CMake (the old Makefile with matmake is kept, but CMake is the
documented way):

    cmake -S . -B build
    cmake --build build
    ./build/sudoku-solver

For the web, with Emscripten:

    emcmake cmake -S . -B build-web
    cmake --build build-web

This gives `build-web/sudoku-solver.html`, which generates a board when the
page is opened and prints it. Set `-DWEB_SHELL_FILE=<file>` to use another
Emscripten shell page.

## Status

- Native: builds with current gcc and clang (only deprecation warnings for
  `std::random_shuffle`). Generating and solving work.
- `-s` without `-d` solves a built-in board that only has two values; the
  rules cannot fill it, so it prints the candidates and stops. Give a real
  board with `-d`.
- Web: not tested in a browser yet. There are no command line arguments
  in the web build, so it only generates a board.
