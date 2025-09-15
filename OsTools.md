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

The original function of the osTools module was to summon OS specific file dialog prompts that allow a user to select a file or folder and communicate the filepath to the program. To invoke a file dialog, use `osToolsFileDialogSave()` or `osToolsFileDialogOpen()`.

## Save

`osToolsFileDialogSave()` takes in three arguments. `OSTOOLS_FILE_DIALOG_FILE` or `OSTOOLS_FILE_DIALOG_FOLDER`, a `prename` string which autofills a default filename, and a list of extensions, which can be `NULL`.

```C
osToolsFileDialogSave(OSTOOLS_FILE_DIALOG_FILE, "", NULL);
list_t *extensions = list_init();
list_append(extensions, (unitype) "txt", 's');
list_append(extensions, (unitype) "csv", 's');
list_append(extensions, (unitype) "json", 's');
list_append(extensions, (unitype) "md", 's');
osToolsFileDialogSave(OSTOOLS_FILE_DIALOG_FILE, "", extensions);
```

The return value of the function is `0` for a successful selection and `-1` if the file dialog was closed or cancelled by the user. The full filepath of the user's selection is available as `osToolsFileDialog.selectedFilenames -> data[0].s`.

```C
if (osToolsFileDialogSave(OSTOOLS_FILE_DIALOG_FILE, "", NULL) != -1) {
    printf("Saved to: %s\n", osToolsFileDialog.selectedFilenames -> data[0].s);
}
```

If the extensions argument is `NULL`, then a global extension list will be used which can be populated by using `osToolsFileDialogAddGlobalExtension()`:

```C
osToolsFileDialogAddGlobalExtension("txt"); // add txt to extension restrictions
osToolsFileDialogAddGlobalExtension("csv"); // add csv to extension restrictions
osToolsFileDialogAddGlobalExtension("json"); // add json to extension restrictions
```

## Open

`osToolsFileDialogOpen()` takes the same arguments as `osToolsFileDialogSave()` with one added to the front, which is either `OSTOOLS_FILE_DIALOG_SINGLE_SELECT` or `OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT`, which can allow the user to select multiple files to open at once.

```C
osToolsFileDialogOpen(OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT, OSTOOLS_FILE_DIALOG_FILE, "", NULL)
```

The return value of the function is `0` for a successful selection and `-1` if the file dialog was closed or cancelled by the user. The full filepath of the user's selection is available as `osToolsFileDialog.selectedFilenames -> data[0].s`, and if multiple files are allowed and selected, they are in subsequent indices of the `osToolsFileDialog.selectedFilenames` list.

```C
if (osToolsFileDialogOpen(OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT, OSTOOLS_FILE_DIALOG_FILE, "", NULL) != -1) {
    printf("Loaded data from: ");
    list_print(osToolsFileDialog.selectedFilenames);
}
```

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
