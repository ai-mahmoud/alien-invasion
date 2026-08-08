# Alien Invasion

An alien-invasion game in C using [SDL3](https://github.com/libsdl-org/SDL),
in its very early stages. Right now the project is a working SDL3 + CMake
scaffold: a fullscreen window that renders a centered "Hello World!" and exits
on any keypress (based on SDL's official hello example, using the SDL3
callback entry points).

## Project layout

```
hello.c          # current entry point (SDL3 callback-based app)
CMakeLists.txt   # builds SDL from source and links the game against it
vendored/SDL     # SDL source, pinned as a git submodule
```

SDL is not committed to this repository — it is a git submodule pinned to a
known-good SDL3 commit, built from source as part of the normal CMake build
(`add_subdirectory(vendored/SDL)`), so no system-wide SDL install is needed.

## Building

```sh
git clone --recurse-submodules https://github.com/ai-mahmoud/alien-invasion.git
cd alien-invasion
cmake -B build
cmake --build build
./build/hello
```

If you already cloned without `--recurse-submodules`, run
`git submodule update --init` first.

Requires CMake ≥ 3.16, a C compiler, and SDL's usual platform build
dependencies (on Linux, the development headers for your windowing system —
see [SDL's install docs](https://wiki.libsdl.org/SDL3/Installation)).

Press any key (or close the window) to quit.
