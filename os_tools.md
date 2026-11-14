The [os_tools](https://github.com/Known4225/turtle/blob/development/include/os_tools.h) module is orthogonal to the capabilities of the turtle graphics engine. That means that you don't have to initialise turtle for this module to work although it does require a GLFW window for clipboard and cursor functions.

# Initialising

To initialise os_tools, pass the `argv[0]` from your main function (which contains the name of your program as well as path information if the program was executed from a directory outside of where it lives) and a GLFW window:

```C
os_tools_init(argv[0], window);
```

All os_tools utilities require the module to be initialised prior to use.

See the [turtle article](https://github.com/Known4225/turtle/wiki/Turtle#creating-a-window) for window creating instructions.

# Functions
- [File Dialog](#file-dialog)
- [Clipboard](#clipboard)
- [Cursor](#cursor)
- [File Utilities](#file-utilities)
  - [Executable Filepath](#executable-filepath)
  - [Listing Files](#listing-files)
  - [Creating and Deleting Folders](#creating-and-deleting-folders)
  - [Memory Mapped Files](#memory-mapped-files)
  - [CSV Parser](#csv-parser)
- [Serial Ports](#serial-ports) (windows only)
- [TCP Sockets](#tcp-sockets)
- [Camera](#camera) (windows only)

# File Dialog

The original function of the os_tools module was to summon OS specific file dialog prompts that allow a user to select a file or folder and communicate the filepath to the program. To invoke a file dialog, use `os_tools_file_dialog_save()` or `os_tools_file_dialog_open()`.

## Save

`os_tools_file_dialog_save()` takes in three arguments. `OSTOOLS_FILE_DIALOG_FILE` or `OSTOOLS_FILE_DIALOG_FOLDER`, a `prename` string which autofills a default filename, and a list of extensions, which can be `NULL`.

```C
os_tools_file_dialog_save(OSTOOLS_FILE_DIALOG_FILE, "", NULL);
list_t *extensions = list_init();
list_append(extensions, (unitype) "txt", 's');
list_append(extensions, (unitype) "csv", 's');
list_append(extensions, (unitype) "json", 's');
list_append(extensions, (unitype) "md", 's');
os_tools_file_dialog_save(OSTOOLS_FILE_DIALOG_FILE, "", extensions);
```

The return value of the function is `0` for a successful selection and `-1` if the file dialog was closed or cancelled by the user. The full filepath of the user's selection is available as `osToolsFileDialog.selectedFilenames -> data[0].s`.

```C
if (os_tools_file_dialog_save(OSTOOLS_FILE_DIALOG_FILE, "", NULL) != -1) {
    printf("Saved to: %s\n", osToolsFileDialog.selectedFilenames -> data[0].s);
}
```

If the extensions argument is `NULL`, then a global extension list will be used which can be populated by using `os_tools_file_dialog_add_global_extension()`:

```C
os_tools_file_dialog_add_global_extension("txt"); // add txt to extension restrictions
os_tools_file_dialog_add_global_extension("csv"); // add csv to extension restrictions
os_tools_file_dialog_add_global_extension("json"); // add json to extension restrictions
```

## Open

`os_tools_file_dialog_open()` takes the same arguments as `os_tools_file_dialog_save()` with one added to the front, which is either `OSTOOLS_FILE_DIALOG_SINGLE_SELECT` or `OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT`, which can allow the user to select multiple files to open at once.

```C
os_tools_file_dialog_open(OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT, OSTOOLS_FILE_DIALOG_FILE, "", NULL)
```

The return value of the function is `0` for a successful selection and `-1` if the file dialog was closed or cancelled by the user. The full filepath of the user's selection is available as `osToolsFileDialog.selectedFilenames -> data[0].s`, and if multiple files are allowed and selected, they are in subsequent indices of the `osToolsFileDialog.selectedFilenames` list.

```C
if (os_tools_file_dialog_open(OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT, OSTOOLS_FILE_DIALOG_FILE, "", NULL) != -1) {
    printf("Loaded data from: ");
    list_print(osToolsFileDialog.selectedFilenames);
}
```

# Clipboard

Clipboard functionality was originally done using OS specific implementation, before I realised that [GLFW](https://www.glfw.org/docs/3.0/group__clipboard.html) already provides this abstraction. The functions are now nothing more than GLFW function wrappers.

```C
os_tools_clipboard_set_text("test345");
printf("Copied \"test345\" to clipboard!\n");
os_tools_clipboard_get_text();
printf("Pasted \"%s\" from clipboard!\n", osToolsClipboard.text);
```

# Cursor

Cursor functionality is also provided by [GLFW](https://www.glfw.org/docs/3.3/group__shapes.html) but with three additional cursors.

```C
/* choose between
GLFW_ARROW_CURSOR
GLFW_IBEAM_CURSOR
GLFW_CROSSHAIR_CURSOR
GLFW_HAND_CURSOR
GLFW_HRESIZE_CURSOR
GLFW_VRESIZE_CURSOR
GLFW_DLESIZE_CURSOR
GLFW_DRESIZE_CURSOR
GLFW_MOVE_CURSOR
cursors */
os_tools_set_cursor(GLFW_IBEAM_CURSOR);
```

You can also use `os_tools_hide_and_lock_cursor()` and `os_tools_show_cursor()`.

# File Utilities

There are a number of different functions to query, modify, and read files

## Executable Filepath

You can retrieve the filepath of the executable (where the program is stored on the computer, not where it was run from) by using `osToolsFileDialog.executableFilepath`. This is useful for referencing files that are at relative locations to the executable even when the program is run from another path (such as when you associate a filetype with an application and then double click a file of that type in windows).

## Listing Files

You can list all of the files and folders that is in a specific directory using `os_tools_file_list()`. Keep in mind that this function returns a list where every even index is a string containing a filename (not the fullpath, just the name) and odd indices is an integer of the size of the previous file in bytes (so index 0 is a name and index 1 is the size of index 0).

You can also list all the folders in a directory using `os_tools_folder_list()`. This returns a list of just names, there are no sizes.

And lastly, you can list all files and folders using `os_tools_file_and_folder_list()`. In this case, files will have a size and folders will have a size of -1.

These lists can be free'd with `list_free()`

## Creating and Deleting Folders

You can use `os_tools_folder_create()` and `os_tools_folder_delete()` to create and delete folders.

## Memory Mapped Files

You can convert the raw bytes of a file to a C array in memory by memory mapping a file. This is done with `os_tools_file_map()` where you pass in a filename and a pointer to a `uint32_t` which will write the size of the file in bytes to the memory pointed to by the pointer. This function will return a heap allocated uint8_t array to memory containing the bytes of the file and will return NULL if the operation failed.

Files can be unmapped by passing the original mapped pointer to `os_tools_file_unmap()`. This function will return `0` on success and `-1` on failure. Note that any changes to the memory will be saved to the disk when this function is called.

```C
uint32_t robertoSize;
uint8_t *roberto = os_tools_file_map("config/roberto.tgl", &robertoSize);
if (roberto != NULL) {
    for (uint32_t i = 0; i < robertoSize; i++) {
        printf("%X ", roberto[i]);
    }
    puts("");
    os_tools_file_unmap(roberto);
}
```

## CSV Parser

os_tools has a simple CSV parser that converts a CSV file to a list. It's not quite as advanced as excel's parser, but quotes should work though escape characters do not. Your mileage may vary.

There are a few different options for loading CSVs, depending on what type you want the data to be and whether it's organised by row or by column.

`os_tools_load_csv_string()` loads a CSV file where every entry is a string in the list. You can choose between `OSTOOLS_CSV_ROW` and `OSTOOLS_CSV_COLUMN` where the returned list of lists has every list be a row of the CSV or a column.

`os_tools_load_csv_double()` works the same way except that only headers of the CSV are strings and the rest of the elements are doubles.

`os_tools_load_csv_int()` where all elements except the headers are integers.

```C
list_t *rowLike = os_tools_load_csv_string("config/test.csv", OSTOOLS_CSV_ROW);
list_t *columnLike = os_tools_load_csv_string("config/test.csv", OSTOOLS_CSV_COLUMN);
if (rowLike != NULL) {
    list_print(rowLike);
}
if (columnLike != NULL) {
    list_print(columnLike);
}
```

# Serial Ports

Serial Port support only works on windows. This allows you to send and receive messages over UART, this is useful for communicating with embedded systems.

Use these functions to send and receive data through serial ports

```C
os_tools_serial_open("COM3", OSTOOLS_BAUD_115200, 100); // name, baud rate, timeout (ms)
uint8_t buffer[8] = {0, 1, 2, 3, 4, 5, 6, 7};
os_tools_serial_send("COM3", buffer, 8); // send buffer through COM3
uint8_t receiveBuffer[8];
os_tools_serial_receive("COM3", receiveBuffer, 8, 100); // receive buffer through COM3 (last argument is timeout in ms)
os_tools_serial_close("COM3");
```

A function `os_tools_serial_list()` also exists to list all detected serial ports. This function returns a list of strings containing the names of the serial ports (`[COM3, COM5, COM19, COM22, ...]`). Find an example in [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c)

# TCP Sockets

os_tools also supports a limited form of TCP/IP sockets (on both windows and linux), also intended for embedded applications (as in, using the library to connect to an embedded server or client). These features have not been tested with general purpose web connections.

The socket layer is lightly abstracted from the original berkeley sockets interface. Each socket is given a user-defined name (null-terminated string), which is used to reference the socket using the osTools socket functions. Here's an example of a TCP client:

```C
os_tools_client_socket_create("Client1", OSTOOLS_PROTOCOL_TCP, "127.0.0.1", "6000", 10000); // name, protocol, server address, port, timeout (ms)
os_tools_socket_send("Client1", (uint8_t *) "Hello World\r\n", strlen("Hello World\r\n")); // send buffer through TCP
uint8_t *buffer = calloc(128, 1);
os_tools_socket_receive("Client1", buffer, 128, 10000); // receive buffer through TCP (last argument is timeout in ms)
printf("Received: %s\n", buffer);
free(buffer);
os_tools_socket_delete("Client1");
```

Here's a simple example of a TCP server:
```C
os_tools_server_socket_create("Server1", OSTOOLS_PROTOCOL_TCP, "6000"); // host a TCP server on port 6000
while (1) {
    os_tools_server_socket_listen("Server1", "Client1"); // listen on server, when connection is received create a new socket called "Client1"
    os_tools_socket_send("Client1", (uint8_t *) "Hello World\r\n", strlen("Hello World\r\n"));
    uint8_t *buffer = calloc(128, 1);
    os_tools_socket_receive("Client1", buffer, 128, 1000);
    printf("Received: %s\n", buffer);
    free(buffer);
    os_tools_socket_delete("Client1");
}
```

Note that the listen function blocks until a client connects (no timeout).

os_tools does not support DNS lookup.

# Camera

os_tools for window also includes camera support for USB cameras.

To find available cameras, use the function `os_tools_camera_list()`. This function returns a list with the following information:
- Camera Name
- Camera Width
- Camera Height
- Camera Frames per Second

For each camera found on the system.

To loop over the names of cameras on the system loop over every fourth element of this list.
```C
list_t *cameras = os_tools_camera_list();
for (int32_t i = 0; i < cameras -> length; i += 4) {
    printf("%s\n", cameras -> data[i].s);
}
```

To open a camera, call `os_tools_camera_open(cameraName)`. Note that only one application can have a specific camera open at a time.
```C
list_t *cameras = os_tools_camera_list();
if (cameras -> length > 0) {
    os_tools_camera_open(camera -> data[0].s);
    os_tools_camera_close(camera -> data[0].s);
}
```

To receive data from a camera, use `os_tools_camera_receive(cameraName, buffer)`. The buffer must be at least the camera's width * height * 3 bytes big, since the data is formatted as RGB.

```C
list_t *cameras = os_tools_camera_list();
if (cameras -> length > 0) {
    uint8_t *buffer = malloc(camera -> data[1].i * camera -> data[2].i * 3);
    os_tools_camera_open(camera -> data[0].s);
    os_tools_camera_receive(camera -> data[0].s, buffer);
    ...
    os_tools_camera_close(camera -> data[0].s);
}
```
