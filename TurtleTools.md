[Turtle Tools](https://github.com/Known4225/turtle/blob/development/include/turtleTools.h) builds on turtle and turtleText to create pre-built UI elements which would be tedious to implement manually. The library is developed on-demand in that whenever I need some kind of interface element for one of my projects, I add it to turtleTools. The current list of elements include:
- [Top ribbon](#ribbon) (only one)
- [Exit popup](#popup) (only one)
- [Buttons](#button)
- [Switches](#switch)
- [Dials](#dial)
- [Sliders](#slider)
- [Scrollbars](#scrollbar)
- [Dropdowns](#dropdown)
- [Textboxes](#textbox)

# Initialising

Unlike turtle and turtleText, turtleTools doesn't have to be explicitly initialised. Instead each of the different components must be individually initialised. Each element has different requirements for what it needs.

# Updating

turtleTools also has its own update function which must be called before `turtleUpdate()`. `turtleToolsUpdate()` will update all of the buttons, switches, and textboxes on the screen every tick. You'll also need to clear the screen at the start of the loop for this module to work correctly. So the basic loop will look like this:
```C
while (turtle.popupClose == 0) {
    start = clock();
    turtleClear(); // clear the screen
    ...
    turtleToolsUpdate(); // update turtleTools
    turtleUpdate(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
}
```

See the [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) included example for more details on how turtleTools is used.

# Ribbon
The top ribbon is this set of dropdowns that are common in editors.

<img width="298" height="253" alt="image" src="https://github.com/user-attachments/assets/0c240aba-d26d-4c9c-94af-a7ae542a5eae" />

To activate this element, use `ribbonInit()`:

```C
ribbonInit("config/ribbonConfig.txt");
```

It requires a configuration file which looks like this:
```
File, New, Save, Save As..., Open
Edit, Undo, Redo, Cut, Copy, Paste
View, Change Theme, GLFW
```
Each row corresponds to a column in the ribbon, with name of the column being the first item of the row. There is only support for one dropdown layer (for example, some applications let you do File -> Preferences -> Key Settings. turtleTools ribbon does not support that extra sideways layer). If the ribbon configuration file is not found or `NULL` is passed in to `ribbonInit()`, then a default ribbon configuration will be used which is identical to the above example.

In order to detect within the program when the user selects one of these options, there is an example function written in [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) called parseRibbonOutput:
```C
void parseRibbonOutput() {
    if (ribbonRender.output[0] == 0) {
        return;
    }
    ribbonRender.output[0] = 0;
    if (ribbonRender.output[1] == 0) { // File
        if (ribbonRender.output[2] == 1) { // New
            printf("New\n");
        }
        if (ribbonRender.output[2] == 2) { // Save
            if (strcmp(osToolsFileDialog.selectedFilename, "null") == 0) {
                if (osToolsFileDialogPrompt(1, "") != -1) {
                    printf("Saved to: %s\n", osToolsFileDialog.selectedFilename);
                }
            } else {
                printf("Saved to: %s\n", osToolsFileDialog.selectedFilename);
            }
        }
        if (ribbonRender.output[2] == 3) { // Save As...
            if (osToolsFileDialogPrompt(1, "") != -1) {
                printf("Saved to: %s\n", osToolsFileDialog.selectedFilename);
            }
        }
        if (ribbonRender.output[2] == 4) { // Open
            if (osToolsFileDialogPrompt(0, "") != -1) {
                printf("Loaded data from: %s\n", osToolsFileDialog.selectedFilename);
            }
        }
    }
    if (ribbonRender.output[1] == 1) { // Edit
        if (ribbonRender.output[2] == 1) { // Undo
            printf("Undo\n");
        }
        if (ribbonRender.output[2] == 2) { // Redo
            printf("Redo\n");
        }
        if (ribbonRender.output[2] == 3) { // Cut
            osToolsClipboardSetText("test123");
            printf("Cut \"test123\" to clipboard!\n");
        }
        if (ribbonRender.output[2] == 4) { // Copy
            osToolsClipboardSetText("test345");
            printf("Copied \"test345\" to clipboard!\n");
        }
        if (ribbonRender.output[2] == 5) { // Paste
            osToolsClipboardGetText();
            printf("Pasted \"%s\" from clipboard!\n", osToolsClipboard.text);
        }
    }
    if (ribbonRender.output[1] == 2) { // View
        if (ribbonRender.output[2] == 1) { // Change theme
            printf("Change theme\n");
            if (tt_theme == TT_THEME_DARK) {
                turtleBgColor(36, 30, 32);
                turtleToolsSetTheme(TT_THEME_COLT);
            } else if (tt_theme == TT_THEME_COLT) {
                turtleBgColor(212, 201, 190);
                turtleToolsSetTheme(TT_THEME_NAVY);
            } else if (tt_theme == TT_THEME_NAVY) {
                turtleBgColor(255, 255, 255);
                turtleToolsSetTheme(TT_THEME_LIGHT);
            } else if (tt_theme == TT_THEME_LIGHT) {
                turtleBgColor(30, 30, 30);
                turtleToolsSetTheme(TT_THEME_DARK);
            }
        } 
        if (ribbonRender.output[2] == 2) { // GLFW
            printf("GLFW settings\n");
        } 
    }
}
```

Use this code as a template to run arbitrary segments of code when the user clicks on different ribbon options.

# Popup

<img width="403" height="120" alt="image" src="https://github.com/user-attachments/assets/37a6902b-5ad8-40ff-8db2-25eedba0abd6" />

The turtleTools popup element is not a general purpose popup (those can be easily constructed using existing turtleTools elements), but is instead a special popup that automatically activates when the user presses the [X] to close the window. The popup also requires a special file to initialise as well as coordinate bounds (minX, minY, maxX, maxY).

```C
popupInit("config/popupConfig.txt", -70, -20, 70, 20);
```

popupConfig.txt:
```
Are you sure you want to close?
Cancel
Close
```

You can have an arbitrary number of options - I typically use three with this configuration for editors that have saving features:
```
Warning: Unsaved changes
Save
Cancel
Close
```

Like the ribbon, the popup has a parsing function to call arbitrary code when the options are selected. See [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) for the example.
```C
void parsePopupOutput(GLFWwindow *window) {
    if (popup.output[0] == 0) {
        return;
    }
    popup.output[0] = 0; // untoggle
    if (popup.output[1] == 0) { // cancel
        turtle.close = 0;
        glfwSetWindowShouldClose(window, 0);
    }
    if (popup.output[1] == 1) { // close
        turtle.popupClose = 1;
    }
}
```

One more thing to note: when creating your main loop, using `while (turtle.close)` will break out of the loop when the [X] is clicked. If you want the popup to intercept this break, use `while (turtle.popupClose)` and then bind one of your popup buttons to toggle `turtle.popupClose` to 1, like in the example above.

# Button

The turtleTools button is a basic button module.

Creating a button requires the following parameters:
- A label (string)
- A variable, which is used as the output of the button
- X coordinate
- Y coordinate
- Size (in coordinates)
```C
int8_t buttonVar = 0;
tt_button_t *button = buttonInit("button", &buttonVar, 150, 20, 10);
```

T