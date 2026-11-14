Turtle libraries are supported for windows and linux only. There is also a browser option using [emscripten](https://emscripten.org/) to compile to webassembly.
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

<img width="815" height="466" alt="image" src="https://github.com/user-attachments/assets/4bc6831c-b1ae-4bc4-afca-24046c8abe9a" />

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

<img width="740" height="429" alt="image" src="https://github.com/user-attachments/assets/4dd68c8a-7cc3-4790-8d5b-47f67997abb2" />

## Editing the Project

Changes to the `turtle.c` code will have to be recompiled to reflect changes in the application using `make rel`. But you won't have to recompile the library (`make lib`) unless you edit the `turtle.h` file.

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

If you are using windows, I would still recommend [getting w64devkit](#building-for-windows) in order to use commands like `make` and you'll also need `gcc` if you want to create singlefile standalone html files.

## Emscripten

The Emscripten compiler can take C code and turn it into webassembly that can run on the browser. There is also a [webassembly glfw port](https://github.com/pongasoft/emscripten-glfw) which can translate the glfw window library that turtle uses to a browser form. Note that not all turtle features work on browser.
- Most osTools features will not work
- Must compile with TURTLE_ENABLE_TEXTURES (fixed function pipeline like `glBegin` are not supported in WebGL)
- Cannot compile using static library (must use TURTLE_IMPLEMENTATION macro in source)
- Textures must be loaded with GL_RGBA (this is a bug that I can't figure out how to fix)
- pthreads don't appear to work (despite [emcc saying they can](https://emscripten.org/docs/porting/pthreads.html), I have not been able to get them to work)

The emcc compiler will by default generate three files. An `.html`, `.js`, and `.wasm` file. This is preferred if you are hosting the application on a server, which has access to multiple files. However if you want a singlefile standalone html file you'll have to make some modifications. See [emscripten documentation](https://emscripten.org/docs/compiling/index.html) for more information.
- [Three file output (for servers)](#three-file-output)
- [Singlefile standalone html](#standalone-html)

## Three file output

The three file solution is ideal for websites and servers.

Use this command to generate an `.html`, `.js`, and `.wasm` file:
```
> emcc turtle.c --shell-file config/turtle_shell.html -sUSE_GLFW=3 -sMAX_WEBGL_VERSION=2 -sASYNCIFY -sINITIAL_MEMORY=1073741824 -DTURTLE_IMPLEMENTATION -DTURTLE_ENABLE_TEXTURES -DTURTLE_ENABLE_SERIAL -DTURTLE_ENABLE_SOCKETS -DTURTLE_ENABLE_CAMERA -DOS_BROWSER -o turtle.html -O3 --embed-file images
```

this command can be automated with `make htmlserver`

Feel free to disable serial, sockets, and camera by removing the corresponding macros. None of those even work on browser, but you'll get linker errors if you use functions relating to them in the code.

The shell file `turtle_shell.html` can also be edited to change the tab name and icon of the html file (it does not get propagated through GLFW, so names and icon given using `turtle_create_window()` and `turtle_create_window_icon()` will not work).

If your code needs a file (for instance, loading a texture from an image file), you can embed the file into the wasm using the `--embed-file <filename>` flag. This can also be done with folders.

If the option is available, using the three file solution is preferred as the project will be both smaller and faster than a standalone html. However you cannot simply run the html in your browser, it must be hosted on a server. You can create a locally hosted server with:
```
> emrun turtle.html
```

this command can be automated with `make runserver`.

## Standalone html

A single standalone html is ideal for distribution and allows you to run the project without any server (you can simply open the html in a browser and it will work).

emcc provides an option for embedding the `.wasm` into the `.js` file, at the cost of a much larger file size. However there is no emcc option to embed the `.js` into the final `.html` file - so I have created the script myself.

Using `make html` will run the following commands:
```
> emcc turtle.c --shell-file config/turtle_shell.html -sUSE_GLFW=3 -sMAX_WEBGL_VERSION=2 -sASYNCIFY -sINITIAL_MEMORY=1073741824 -sWASM=0 -DTURTLE_IMPLEMENTATION -DTURTLE_ENABLE_TEXTURES -DTURTLE_ENABLE_SERIAL -DTURTLE_ENABLE_SOCKETS -DTURTLE_ENABLE_CAMERA -DOS_BROWSER -Oz -o turtle.html --embed-file images
> gcc config/combine.c -o combine.exe
> ./combine.exe turtle.html
> rm combine.exe
```

This uses a program called `combine` to embed the javascript directly into the final html (through a `<script>` tag).

Feel free to disable serial, sockets, and camera by removing the corresponding macros. None of those even work on browser, but you'll get linker errors if you use functions relating to them in the code.

The shell file `turtle_shell.html` can also be edited to change the tab name and icon of the html file (it does not get propagated through GLFW, so names and icon given using `turtle_create_window()` and `turtle_create_window_icon()` will not work).

If your code needs a file (for instance, loading a texture from an image file), you can embed the file into the wasm using the `--embed-file <filename>` flag. This can also be done with folders.

Additionally, if you don't care to combine the javascript and html into one file you can just run
```
> emcc turtle.c --shell-file config/turtle_shell.html -sUSE_GLFW=3 -sMAX_WEBGL_VERSION=2 -sASYNCIFY -sINITIAL_MEMORY=1073741824 -sWASM=0 -DTURTLE_IMPLEMENTATION -DTURTLE_ENABLE_TEXTURES -DTURTLE_ENABLE_SERIAL -DTURTLE_ENABLE_SOCKETS -DTURTLE_ENABLE_CAMERA -DOS_BROWSER -Oz -o turtle.html --embed-file images
```

And you'll get an `.html` and a `.js` file. This `.html` file can still run without a server (somehow), so if that's your only goal this is also an option.