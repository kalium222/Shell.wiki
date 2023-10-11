# Wiki For This Tiny Shell
Hello! This is the wiki page for `mumsh`. It is a very simple C-written shell behaves like `bash`.

## Get Source Code
To play with this tiny shell, you need to get the source code and build it. 
You can download the source code in `release` directly or clone this repo to your computer.

## Build
You can directly build this code with any compiler you want.
```bash
gcc *.c -o shell
clang *.c -o shell
```
Or you want to use `cmake`, you can
```bash
mkdir build
cd build
cmake ..
make
```
You can find the executable file `shell` in `build` folder.
Be attention, this cmakelist uses `clang-16`. Make sure you have it installed in your computer.
