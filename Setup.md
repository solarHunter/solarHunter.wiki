# Dependencies
The game is built in SDL2 with the SDL2_ttf, SDL_mixer and SDL2_image libraries

The game is being developed in Gnu/Linux and Mac, so other platforms may or may not be supported.

# Build

The game is split in two layers, the engine (everything inside src/engine) and the game itself. The engine is compiled as library and staticlly linked into the project

After installing the SDL dependencies and the OS build utils just use the `make` command

There are several options in the make file, the most important ones are:

### make

Builds the whole project, first the engine and then the game itself, this option also creates the dev directory structure and copies the assets

### make engine

Builds the engine as static library (engine.a), it's stored in the src/engine/ directory (will change soon)

### make build

Builds the game using the existing engine.a library, it doesn't recompiles the engine or create the directory structure

### make clean

Bye bye everything, it removes every compiled library and binary for the used architecture

### make cleanall

Same as clean but also deletes other arch builds

### make debug

Builds the project with -g so it can be debugged using gdb (the engine is not recompiled)

### make keep

Builds everything but keeps the .o

# Structure

The builds are stored in the bin folder, this folder is split into different OS, inside those, the buidls are splitted into architecture and version.

# Versioning

Right now the version number is taken from the number of commits in the master branch and the architecture, the current compile version can be shown by running `make version`