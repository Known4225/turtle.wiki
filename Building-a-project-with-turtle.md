Turtle libraries are supported for windows and linux only. I unfortunately don't own a mac.
- Building for Windows
- Building for Linux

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

We'll use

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
- X11 (`sudo apt-get install libx11-dev`)
- 