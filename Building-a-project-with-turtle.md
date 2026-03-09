Turtle libraries are supported for windows and linux only.
- [Building for Windows](#building-for-windows)
- [Building for Linux](#building-for-linux)
- [Building for Browser](#building-for-browser)

# Building for Windows

Building a project for windows requires gcc and a few windows libraries. I recommend downloading and installing [w64devkit](https://github.com/skeeto/w64devkit/releases) for `gcc`, `make`, and other linux utilities.

To install w64devkit, go to the [releases](https://github.com/skeeto/w64devkit/releases) tab on github and download the windows binary (x64 for 64-bit windows, x86 for 32-bit windows - most modern machines are 64-bit). Once you download and unzip the file, add the `w64devkit/bin/` folder (the one containing `gcc.exe`) to your [PATH](https://stackoverflow.com/questions/44272416/add-a-folder-to-the-path-environment-variable-in-windows-10-with-screenshots).

Check to make sure that `gcc` is installed by opening a terminal and typing `gcc --version`.
```
> gcc --version
gcc (GCC) 15.1.0
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

Your version may vary, any version should work.

Binaries for the glad and glfw libraries for windows on x86-64 are included in the [Windows folder](https://github.com/Known4225/turtle/tree/main/Windows). If you have a 32-bit windows or ARM windows machine, roughly follow the [glad](#glad) and [glfw](#glfw) linux instructions to create the necessary glad and glfw binaries.

## Example Project

Now we'll build the [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) example project from the turtle repository. This can be done using the [Makefile](https://github.com/Known4225/turtle/blob/main/Makefile) or directly from the command line.

This command will build the example project:
```
> gcc turtle.c -L./Windows -lturtle -lglfw3 -lopengl32 -lgdi32 -lglad -lole32 -luuid -lwsock32 -lWs2_32 -lMf -lMfplat -lmfreadwrite -lmfuuid -DOS_WINDOWS -O3 -o turtle.exe
```
You can instead type `make winrel` to automate this command.

You can now run `turtle.exe`, you should see this window appear:

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/5b0b874b-d479-4fb8-bdc4-75991a22fcb7" />

## Building the Library

You probably won't need to build the library unless you edit the [turtle.h](https://github.com/Known4225/turtle/blob/main/turtle.h) file, but it can be done with these three commands:
```
> cp turtle.h turtlelib.c
> gcc turtlelib.c -c -DTURTLE_IMPLEMENTATION -DTURTLE_ENABLE_TEXTURES -DTURTLE_ENABLE_SERIAL -DTURTLE_ENABLE_SOCKETS -DTURTLE_ENABLE_CAMERA -DOS_WINDOWS -O3 -o Windows/turtle.lib
> rm turtlelib.c
```
You can automate this process with `make winlib`

You can also build a library with certain features turned off by removing the `-DTURTLE_ENABLE_TEXTURES`, `-DTURTLE_ENABLE_SERIAL`, `-DTURTLE_ENABLE_SOCKETS`, `-DTURTLE_ENABLE_CAMERA` flags. Libraries with reduced features will require less dependencies and lead to smaller binaries.

| Feature | Libraries |
|---------|-----------|
| Textures | No additional libraries |
| Serial | No additional libraries |
| Sockets | -lwsock32 -lWs2_32 |
| Camera | -lMf -lMfplat -lmfreadwrite -lmfuuid |

## Library vs Source

You can also build the project without building the library by removing the `-lturtle` flag from the project compilation command. If you do this you'll have to include the line `#define TURTLE_IMPLEMENTATION` above where you `#include "turtle.h"`. It will also cause the compilation to take longer, which is why using the library is the default method of building a project. There are no functional differences between building with the library or with source.

Build with library command:
```
> gcc turtle.c -L./Windows -lturtle -lglfw3 -lopengl32 -lgdi32 -lglad -lole32 -luuid -lwsock32 -lWs2_32 -lMf -lMfplat -lmfreadwrite -lmfuuid -DOS_WINDOWS -O3 -o turtle.exe
```

Build with source command:
```
> gcc turtle.c -L./Windows -lglfw3 -lopengl32 -lgdi32 -lglad -lole32 -luuid -lwsock32 -lWs2_32 -lMf -lMfplat -lmfreadwrite -lmfuuid -DOS_WINDOWS -O3 -o turtle.exe
```

# Building for Linux

Most linux distributions come with `gcc` already. Check to make sure that you have `gcc` by running `gcc --version` in the terminal.

```
$ gcc --version
gcc (Ubuntu 11.4.0-1ubuntu1~22.04) 11.4.0
Copyright (C) 2021 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

Any version will work.

One thing that you'll need for linux is to install all of the required packages for all of the libraries used by turtle.
- math (libm, `<math.h>`, couldn't find a source)
- X11 (`sudo apt install libx11-dev`)
- GL (`sudo apt install libgl1-mesa-dev`)
- GLU (`sudo apt install libglu1-mesa-dev`)
- glad (special instructions below)
- glfw (special instructions below)

## Glad

If you happen to be on an x86-64 CPU, then the existing binary inside the [Linux folder](https://github.com/Known4225/turtle/tree/main/Linux) in the repository may already work out of the box.

turtle uses OpenGL 3.3 Core profile with the glad loader. Code for this version is available using the [glad web interface](https://glad.dav1d.de/#profile=core&language=c&specification=gl&loader=on&api=gl%3D3.3).
- From [this link](https://glad.dav1d.de/#profile=core&language=c&specification=gl&loader=on&api=gl%3D3.3), click `Generate` at the bottom of the page and download the `glad.zip` folder.
- Unzip the folder and open a terminal in the `src` folder
- Run this command `gcc -c glad.c -I../include -O3 -o libglad.a`, this will generate a file in this folder `libglad.a`
- Take the `libglad.a` file and put it in the [Linux folder](https://github.com/Known4225/turtle/tree/main/Linux) in the repository.

## GLFW

If you happen to be on an x86-64 CPU, then the existing binary inside the [Linux folder](https://github.com/Known4225/turtle/tree/main/Linux) in the repository may already work out of the box.

turtle uses [glfw version 3.3.8](https://github.com/glfw/glfw/releases/tag/3.3.8) (though it may work with newer versions but I have not tested them). GLFW provides [build instructions](https://www.glfw.org/docs/3.3/compile.html#:~:text=GLFW%20uses%20CMake%20to%20generate,download%20CMake%20from%20their%20site). Here are the steps I took:
- Download `glfw-3.3.8.zip` from the [releases page](https://github.com/glfw/glfw/releases/tag/3.3.8)
- Unzip the zip file and open a terminal in the `glfw-3.3.8` folder (the one with the `README.md` in it)
- Install these packages `sudo apt install xorg-dev libwayland-dev libxkbcommon-dev wayland-protocols extra-cmake-modules cmake`
- Run this command `cmake -S . -B build`
- Run this command `build/make`
- The output will be `glfw-3.3.8/src/libglfw3.a`, take that file and put it in the [Linux folder](https://github.com/Known4225/turtle/tree/main/Linux) in the repository

## Example Project

Now we'll build the [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) example project from the turtle repository. This can be done using the [Makefile](https://github.com/Known4225/turtle/blob/main/Makefile) or directly from the command line.

The first thing to do is build the static turtle library. This is done by using:
```
$ cp turtle.h turtlelib.c
$ gcc turtlelib.c -c -DTURTLE_IMPLEMENTATION -DTURTLE_ENABLE_TEXTURES -DTURTLE_ENABLE_SERIAL -DTURTLE_ENABLE_SOCKETS -DTURTLE_ENABLE_CAMERA -DOS_LINUX -O3 -o Linux/libturtle.a
$ rm turtlelib.c
```
Alternatively, use `make lib` to automate these three commands. You'll also get some warnings when compiling, I just ignore them.

You can also build a library with certain features turned off by removing the `-DTURTLE_ENABLE_TEXTURES`, `-DTURTLE_ENABLE_SERIAL`, `-DTURTLE_ENABLE_SOCKETS`, `-DTURTLE_ENABLE_CAMERA` flags. Libraries with reduced features will require less dependencies and lead to smaller binaries.

Serial and Camera support is not currently implemented for linux.

Then build the example project with:
```
$ gcc turtle.c -L./Linux -lturtle -lglfw3 -lm -lX11 -lglad -lGL -lGLU -DOS_LINUX -O3 -o turtle.o
```
This command will not print anything if it succeeds. You can also automate this command with `make rel` (make release).

Then you can run the project with
```
$ ./turtle.o
```

You should see a window appear:

<img width="768" height="444" alt="image" src="https://github.com/user-attachments/assets/5f27eb0e-e03a-472d-9a0a-04b8cd123aee" />

## Editing the Project

Changes to the turtle.c code will have to be recompiled to reflect changes in the application using `make rel`. But you won't have to recompile the library (`make lib`) unless you edit the `turtle.h` file.

## Library vs Source

You can also build the project without building the library by removing the `-lturtle` flag from the project compilation command. If you do this you'll have to include the line `#define TURTLE_IMPLEMENTATION` above where you `#include "turtle.h"`. It will also cause the compilation to take longer, which is why using the library is the default method of building a project. There are no functional differences between building with the library or with source.

Build with library command:
```
$ gcc turtle.c -L./Linux -lturtle -lglfw3 -ldl -lm -lX11 -lglad -lGL -lGLU -lpthread -DOS_LINUX -O3 -o turtle.o
```

Build with source command:
```
$ gcc turtle.c -L./Linux -lglfw3 -ldl -lm -lX11 -lglad -lGL -lGLU -lpthread -DOS_LINUX -O3 -o turtle.o
```

# Building for Browser

Applications using turtle can be compiled into a standalone html file that can run on any browser that supports [Webassembly](https://webassembly.org/) and [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) (which is almost every modern browser).

To do this, you'll need to download and install the [emcc compiler](https://emscripten.org/docs/getting_started/downloads.html)

| Windows | Linux |
| ------- | ----- |
| `> git clone https://github.com/emscripten-core/emsdk.git`<br>`> cd emsdk`<br>`> emsdk install latest`<br>Then add the following folders to your [PATH](https://stackoverflow.com/questions/44272416/add-a-folder-to-the-path-environment-variable-in-windows-10-with-screenshots):<br>`<parent-folder>\emsdk`<br>`<parent-folder>\emsdk\upstream\bin`<br>`<parent-folder>\emsdk\upstream\emscripten` | `$ git clone https://github.com/emscripten-core/emsdk.git`<br>`$ cd emsdk`<br>`$ ./emsdk install latest`<br>Then add the following folders to your [PATH](https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path):<br>`<parent-folder>/emsdk`<br>`<parent-folder>/emsdk/upstream/bin`<br>`<parent-folder>/emsdk/upstream/emscripten`<br>

Ensure that you have the `emcc` compiler by opening a terminal and typing `emcc --version`.
```
> emcc --version
emcc (Emscripten gcc/clang-like replacement + linker emulating GNU ld) 5.0.2 (dc80f645ee70178c11666de0c3860d9e064d50e4)
Copyright (C) 2026 the Emscripten authors (see AUTHORS.txt)
This is free and open source software under the MIT license.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

Your version may vary, any version should work.

