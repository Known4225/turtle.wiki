The [osTools](https://github.com/Known4225/turtle/blob/development/include/osTools.h) module is orthogonal to the capabilities of the turtle graphics engine. That means that you don't have to initialise turtle for this module to work although it does require a GLFW window for clipboard and cursor functions.

# Initialising

To initialise osTools, pass the `argv[0]` from your main function (which contains the name of your program as well as path information if the program was executed from a directory outside of where it lives) and a GLFW window:

```C
osToolsInit(argv[0], window);
```

See the [turtle article](https://github.com/Known4225/turtle/wiki/Turtle#creating-a-window) for window creating instructions.

# Functions
- [File Dialog](#file-dialog)
- [Clipboard](#clipboard)
- [Cursor](#cursor)
- [File Utilities](#file-utilities)
  - [Executable Filepath](#executable-filepath)
  - [Listing Files](#listing-files)
  - [Creating and Deleting Files and Folders](#creating-and-deleting-files-and-folders)
  - [Memory Mapped Files](#memory-mapped-files)
  - [CSV Parser](#csv-parser)
- [Serial COM](#serial-com) (windows only)
- [TCP Sockets](#tcp-sockets) (windows only)

# File Dialog

The original function of the osTools module was to summon OS specific file dialog prompts that allow a user to select a file or folder and communicate the filepath to the program. To

# Clipboard

# Cursor

# File Utilities

## Executable Filepath

## Listing Files

## Creating and Deleting Files and Folders

## Memory Mapped Files

## CSV Parser

# Serial COM

# TCP Sockets
