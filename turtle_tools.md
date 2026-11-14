[Turtle Tools](https://github.com/Known4225/turtle/blob/development/include/turtle_tools.h) builds on turtle and turtleText to create pre-built UI elements which would be tedious to implement manually. The library is developed on-demand in that whenever I need some kind of interface element for one of my projects, I add it to turtle_tools. The current list of elements include:
- [Top ribbon](#ribbon) (only one)
- [Popups](#popup)
- [Buttons](#button)
- [Switches](#switch)
- [Dials](#dial)
- [Sliders](#slider)
- [Scrollbars](#scrollbar)
- [Contexts](#context)
- [Dropdowns](#dropdown)
- [Textboxes](#textbox)
- [Readers](#reader)

# Initialising

Unlike turtle and turtleText, turtle_tools doesn't have to be explicitly initialised. Instead each of the different components must be individually initialised. Each element has different requirements for what it needs.

# Updating

turtle_tools also has its own update function which must be called before `turtle_update()`. `turtle_tools_update()` will update all of the buttons, switches, and textboxes on the screen every tick. You'll also need to get the mouse coordinates and clear the screen at the start of the loop for this module to work correctly. So the basic loop will look like this:
```C
while (turtle.popup_close == 0) {
    start = clock();
    turtle_get_mouse_coordinates(NULL, NULL); // required for mouse functionality of turtle_tools
    turtle_clear(); // clear the screen
    ...
    turtle_tools_update(); // update turtle_tools
    turtle_update(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
}
```

See the [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) included example for more details on how turtle_tools is used.

# Themes

There are four pre-built themes for turtle_tools which will change the colours of turtle_tools UI elements. To select a theme, use the `turtle_tools_set_theme()` function.

```C
turtle_tools_set_theme(TT_THEME_LIGHT);
turtle_tools_set_theme(TT_THEME_DARK);
turtle_tools_set_theme(TT_THEME_NAVY);
turtle_tools_set_theme(TT_THEME_COLT);
```

## Custom Themes

You can customise any single colour from a theme by using the `turtle_tools_override_color()` function.
```C
turtle_tools_override_color(TT_COLOR_BACKGROUND, 66, 63, 59);
turtle_tools_override_color(TT_COLOR_TEXT, 189, 200, 203);
turtle_tools_override_color(TT_COLOR_COMPONENT, 93, 82, 73);
turtle_tools_override_color(TT_COLOR_TERTIARY, 241, 245, 200);
```
For a full list of colours, see [turtle_tools.h](https://github.com/Known4225/turtle/blob/development/include/turtle_tools.h) (line 119).

# Color

The default colors of an element is defined by the turtle_tools theme. It will change if the theme is changed.

To change the colors of an element, override the color indices in the element's `color` field. A table of default colors can be found in [turtle_tools.c](https://github.com/Known4225/turtle/blob/development/source/turtle_tools.c) (line 30):

```C
int32_t turtleToolsColorDefault[] = {
    /*         none                           button                         switch                            dial                           slider                          textbox                        dropdown                         scrollbar                      context                       variable reader                   list reader                     ribbon                           popup               */
    0,                              TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_TEXT_BASE,             TT_COLOR_TEXT_BASE,             TT_COLOR_TEXT_BASE,             TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_TEXT_BASE,             0,                              TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_BLACK,                 TT_COLOR_BLACK,                 TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_TEXT_ALTERNATE,        
    0,                              TT_COLOR_COMPONENT,             TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_TEXT_BASE,             TT_COLOR_COMPONENT_ALTERNATE,   TT_COLOR_COMPONENT_BASE,        TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_COMPONENT_BASE,        TT_COLOR_COMPONENT_BASE,        TT_COLOR_WHITE,                 TT_COLOR_WHITE,                 TT_COLOR_COMPONENT_HIGHLIGHT,   TT_COLOR_COMPONENT_ALTERNATE,   
    0,                              TT_COLOR_COMPONENT_HIGHLIGHT,   TT_COLOR_COMPONENT_BASE,        0,                              TT_COLOR_BACKGROUND_COMPLEMENT, TT_COLOR_TEXT_HIGHLIGHT,        TT_COLOR_COMPONENT_BASE,        TT_COLOR_COMPONENT_COMPLEMENT,  TT_COLOR_COMPONENT_HIGHLIGHT,   TT_COLOR_LIGHT_GREY,            TT_COLOR_LIGHT_GREY,            TT_COLOR_COMPONENT_HIGHLIGHT,   TT_COLOR_COMPONENT_HIGHLIGHT,   
    0,                              TT_COLOR_TEXT_BASE,             TT_COLOR_COMPONENT_HIGHLIGHT,   0,                              0,                              TT_COLOR_TEXT_ALTERNATE,        TT_COLOR_COMPONENT_HIGHLIGHT,   TT_COLOR_BACKGROUND_ALTERNATE,  0,                              TT_COLOR_ORANGE,                TT_COLOR_RED_ALTERNATE,         TT_COLOR_COMPONENT,             TT_COLOR_COMPONENT,             
    0,                              TT_COLOR_COMPONENT_COMPLEMENT,  TT_COLOR_BACKGROUND_ALTERNATE,  0,                              0,                              TT_COLOR_BLUE,                  TT_COLOR_COMPONENT_HIGHLIGHT,   TT_COLOR_BACKGROUND_HIGHLIGHT,  0,                              0,                              TT_COLOR_WHITE_ALTERNATE,       TT_COLOR_COMPONENT,             0,                              
    0,                              0,                              TT_COLOR_TERTIARY_BASE,         0,                              0,                              0,                              TT_COLOR_TEXT_ALTERNATE,        0,                              0,                              0,                              TT_COLOR_DARK_GREY_ALTERNATE,   0,                              0,                              
    0,                              0,                              0,                              0,                              0,                              0,                              0,                              0,                              0,                              0,                              TT_COLOR_DARK_GREY,             0,                              0,                              
    0,                              0,                              0,                              0,                              0,                              0,                              0,                              0,                              0,                              0,                              TT_COLOR_DARK_GREY,             0,                              0,                              
};
```

For example, if you want to change a button's colours:
```C
turtle_tools_button_t *button = turtle_tools_button_init("button", NULL, 0, 0, 10);
button -> color[TT_COLOR_SLOT_BUTTON_TEXT] = TT_COLOR_BLACK;
button -> color[TT_COLOR_SLOT_BUTTON] = TT_COLOR_ORANGE;
button -> color[TT_COLOR_SLOT_BUTTON_SELECT] = TT_COLOR_ORANGE_ALTERNATE;
button -> color[TT_COLOR_SLOT_BUTTON_SELECTED_TEXT] = TT_COLOR_BLACK;
button -> color[TT_COLOR_SLOT_BUTTON_CLICKED] = TT_COLOR_RED;
```

You can also create custom colours if you want to specify the RGB values of a color.

```C
turtle_tools_button_t *button = turtle_tools_button_init("button", NULL, 0, 0, 10);
turtle_tools_override_color(TT_COLOR_CUSTOM_0, 222, 124, 33);
button -> color[TT_COLOR_SLOT_BUTTON] = TT_COLOR_CUSTOM_0;
```

Themed colours like `TT_COLOR_BACKGROUND`, `TT_COLOR_TEXT`, and `TT_COLOR_COMPONENT` will change if you change the turtle_tools theme (using `turtle_tools_set_theme()`). Colours like `TT_COLOR_CYAN`, `TT_COLOR_MAGENTA`, and `TT_COLOR_YELLOW` as well as any custom colours under `TT_COLOR_CUSTOM_0` through `TT_COLOR_CUSTOM_63` are not changed when the theme is changed. For a full list of colours and for the names of element colour slots, see [turtle_tools.h](https://github.com/Known4225/turtle/blob/development/include/turtle_tools.h) (lines 119 and 240)

# Ribbon
The top ribbon is this set of dropdowns that are common in editors.

<img width="298" height="253" alt="image" src="https://github.com/user-attachments/assets/0c240aba-d26d-4c9c-94af-a7ae542a5eae" />

To activate this element, use `turtle_tools_ribbon_init()`:

```C
turtle_tools_ribbon_init("config/ribbonConfig.txt");
```

It requires a configuration file which looks like this:
```
File, New, Save, Save As..., Open
Edit, Undo, Redo, Cut, Copy, Paste
View, Change Theme, GLFW
```
Each row corresponds to a column in the ribbon, with name of the column being the first item of the row. There is only support for one dropdown layer (for example, some applications let you do File -> Preferences -> Key Settings. turtle_tools ribbon does not support that extra sideways layer). If the ribbon configuration file is not found or `NULL` is passed in to `turtle_tools_ribbon_init()`, then a default ribbon configuration will be used which is identical to the above example.

In order to detect within the program when the user selects one of these options, there is an example function written in [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) called parse_ribbon_output:
```C
void parse_ribbon_output() {
    if (turtleToolsRibbon.output[0] == 0) {
        return;
    }
    turtleToolsRibbon.output[0] = 0;
    if (turtleToolsRibbon.output[1] == 0) { // File
        if (turtleToolsRibbon.output[2] == 1) { // New
            list_clear(osToolsFileDialog.selectedFilenames);
            printf("New\n");
        }
        if (turtleToolsRibbon.output[2] == 2) { // Save
            if (osToolsFileDialog.selectedFilenames -> length == 0) {
                if (os_tools_file_dialog_save(OSTOOLS_FILE_DIALOG_FILE, "Save.txt", NULL) != -1) {
                    printf("Saved to: %s\n", osToolsFileDialog.selectedFilenames -> data[0].s);
                }
            } else {
                printf("Saved to: %s\n", osToolsFileDialog.selectedFilenames -> data[0].s);
            }
        }
        if (turtleToolsRibbon.output[2] == 3) { // Save As...
            list_clear(osToolsFileDialog.selectedFilenames);
            if (os_tools_file_dialog_save(OSTOOLS_FILE_DIALOG_FILE, "Save.txt", NULL) != -1) {
                printf("Saved to: %s\n", osToolsFileDialog.selectedFilenames -> data[0].s);
            }
        }
        if (turtleToolsRibbon.output[2] == 4) { // Open
            list_clear(osToolsFileDialog.selectedFilenames);
            if (os_tools_file_dialog_open(OSTOOLS_FILE_DIALOG_MULTIPLE_SELECT, OSTOOLS_FILE_DIALOG_FILE, "", NULL) != -1) {
                printf("Loaded data from: ");
                list_print(osToolsFileDialog.selectedFilenames);
            }
        }
    }
    if (turtleToolsRibbon.output[1] == 1) { // Edit
        if (turtleToolsRibbon.output[2] == 1) { // Undo
            printf("Undo\n");
        }
        if (turtleToolsRibbon.output[2] == 2) { // Redo
            printf("Redo\n");
        }
        if (turtleToolsRibbon.output[2] == 3) { // Cut
            os_tools_clipboard_set_text("test123");
            printf("Cut \"test123\" to clipboard!\n");
        }
        if (turtleToolsRibbon.output[2] == 4) { // Copy
            os_tools_clipboard_set_text("test345");
            printf("Copied \"test345\" to clipboard!\n");
        }
        if (turtleToolsRibbon.output[2] == 5) { // Paste
            os_tools_clipboard_get_text();
            printf("Pasted \"%s\" from clipboard!\n", osToolsClipboard.text);
        }
    }
    if (turtleToolsRibbon.output[1] == 2) { // View
        if (turtleToolsRibbon.output[2] == 1) { // Change theme
            printf("Change theme\n");
            if (turtleToolsTheme == TT_THEME_DARK) {
                turtle_tools_set_theme(TT_THEME_COLT);
            } else if (turtleToolsTheme == TT_THEME_COLT) {
                turtle_tools_set_theme(TT_THEME_NAVY);
            } else if (turtleToolsTheme == TT_THEME_NAVY) {
                turtle_tools_set_theme(TT_THEME_LIGHT);
            } else if (turtleToolsTheme == TT_THEME_LIGHT) {
                turtle_tools_set_theme(TT_THEME_DARK);
            }
        }
        if (turtleToolsRibbon.output[2] == 2) { // GLFW
            printf("GLFW settings\n");
        }
    }
}
```

Use this code as a template to run arbitrary segments of code when the user clicks on different ribbon options.

## Alternate initialisation

If the configuration file is not found, the program will use a default ribbon configuration which is identical to the `ribbonConfig.txt` example.

For more portable executables that don't rely on extra configuration files, the ribbon can also be initialised with a list from within the program
```C
list_t *ribbonConfig = list_init();
list_append(ribbonConfig, (unitype) "File, New, Save, Save As..., Open", 's');
list_append(ribbonConfig, (unitype) "Edit, Undo, Redo, Cut, Copy, Paste", 's');
list_append(ribbonConfig, (unitype) "View, Change Theme, GLFW", 's');
turtle_tools_ribbon_init_list(ribbonConfig);
```

The list must contain only strings, each item in the list substitutes a line in a configuration file.

# Popup

<img width="403" height="120" alt="image" src="https://github.com/user-attachments/assets/37a6902b-5ad8-40ff-8db2-25eedba0abd6" />

The turtle_tools popup element is very simple. It displays a message on the screen and gives the user a number of options in the form of buttons. To create a popup, you must supply two lists of strings with the message and options. Each item in the message list is a line of the popup's message, and each item in the options list is a button. You'll also need an X, Y, and size coordinate values.

```C
popupMessage = list_init();
list_append(popupMessage, (unitype) "Are you sure you want to close?", 's');
list_t *popupOptions = list_init();
list_append(popupOptions, (unitype) "Cancel", 's');
list_append(popupOptions, (unitype) "Close", 's');
turtle_tools_popup_t *popup = turtle_tools_popup_init(popupMessage, popupOptions, 0, 0, 10);
```

The popup output can be read using `popup->index`. The index reflects the index of the option that the user has clicked. It is `-1` before the user has clicked any option.

```C
/* in main loop */
if (popup -> index >= 0) {
    if (popup -> index == 0) { // Cancel
        ...
    }
    if (popup -> index == 1) { // Close
        ...
    }
    ...
    popup -> enabled = TT_ELEMENT_HIDE;
    popup -> index = -1;
}
```

# Button

The button comes in four styles:

| Default | Rounded Rectangle | Circle | Text |
| ------- | ----------------- | ------ | ---- |
| <img width="96" height="43" alt="image" src="https://github.com/user-attachments/assets/a6735477-47f6-4a55-b395-feb84316760e" /> | <img width="249" height="47" alt="image" src="https://github.com/user-attachments/assets/16f47780-7942-4171-b946-d508083ff7c4" /> | <img width="178" height="180" alt="image" src="https://github.com/user-attachments/assets/d1a97505-9bd3-43ff-851f-b69198a6ffd7" /> | <img width="154.5" height="31" alt="image" src="https://github.com/user-attachments/assets/949c88c3-546c-4116-af0e-13a660de99bd" /> |

Creating a button requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A pointer to a variable of type `int8_t`, which is used as the output of the button (can be `NULL`)
- X coordinate (center)
- Y coordinate (center)
- Size (in coordinates)
```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
```

To use the button, check the button variable every cycle in the main loop. The variable's value will be `1` when the button is being pressed and `0` otherwise. A typical application of a button is to run a function when it's clicked but not continuously if it's held down. The turtle_tools button has a simple solution for both use cases of one-time presses and continuous functions. If you want to run a function only one time, use code like this:
```C
if (buttonVar) {
    printf("button clicked\n");
    buttonVar = 0;
}
```

If you want to run a function continuously as the button is pressed, use code like this:
```C
if (buttonVar) {
    yposition += 5;
}
```

In general, writing to the buttonVar won't allow you to "phantom" click the button (the button won't change appearance if you set the buttonVar to 1 while the button isn't being clicked). Rather, the mechanism is that the variable is "pulled down" continuously if the button isn't clicked, and when you click the button it is "set high" and "left floating" - so it can be set back low if desired.

## Additional Button Options

There are four distinct button styles that any given button can morph between. Those styles are:
```C
typedef enum {
    TT_BUTTON_STYLE_RECTANGLE = 0,
    TT_BUTTON_STYLE_ROUNDED_RECTANGLE = 1,
    TT_BUTTON_STYLE_CIRCLE = 2,
    TT_BUTTON_STYLE_TEXT = 3,
} turtle_tools_button_style_t;
```
When you create a button, it defaults to `TT_BUTTON_STYLE_RECTANGLE`. To change the button style, set the `style` field of the button:
```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
button -> style = TT_BUTTON_STYLE_ROUNDED_RECTANGLE;
```

You can also align the button to left, center, and right (default center):
```C
typedef enum {
    TT_BUTTON_ALIGN_LEFT = 0,
    TT_BUTTON_ALIGN_CENTER = 1,
    TT_BUTTON_ALIGN_RIGHT = 2,
} tt_button_align_t;
```

```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
button -> align = TT_BUTTON_ALIGN_LEFT;
```

You can also disable or hide the button without deleting it by setting the button's `enabled` field:

Disable the functionality of the button:
```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
button -> enabled = TT_ELEMENT_NO_MOUSE;
```

Hide the button:
```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
button -> enabled = TT_ELEMENT_HIDE;
```

Re-enable the button:
```C
button -> enabled = TT_ELEMENT_ENABLED;
```

To delete a button, use `turtle_tools_button_free()`:
```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
turtle_tools_button_free(button);
```

## Additional Button Outputs

The button's output can also be read from the button's `status` field. The button's `status` is `0` when it is idle, `-1` if the mouse is hovering over the button, `2` for one tick when the button is pressed, and `1` when the button is held down.

```C
int8_t buttonVar = 0;
turtle_tools_button_t *button = turtle_tools_button_init("button", &buttonVar, 150, 20, 10);
if (button -> status == TT_STATUS_IDLE) {
    /* button is idle */
}
if (button -> status == TT_STATUS_HOVER) {
    /* mouse is touching button */
}
if (button -> status == TT_STATUS_CLICK_FIRST_TICK) {
    /* button just got clicked */
}
if (button -> status == TT_STATUS_CLICK) {
    /* button is being held down */
}
```

# Switch

The switch comes in five styles:

| Default | Sideswipe | Checkbox | Xbox | Triangle |
| ------- | --------- | -------- | ---- | -------- |
| <img width="80" height="63" alt="image" src="https://github.com/user-attachments/assets/055f9495-cd18-4900-96ba-42840f94aa10" /> | <img width="187" height="34" alt="image" src="https://github.com/user-attachments/assets/614ad6ec-ce89-4dbf-9f79-0c718bdd98bb" /> | <img width="151" height="30" alt="image" src="https://github.com/user-attachments/assets/efe72f7b-4fc3-4570-956f-c03a5b4764dd" /> | <img width="97" height="30" alt="image" src="https://github.com/user-attachments/assets/18e12b8b-0b26-43ff-a468-04ac6750f478" /> | <img width="117" height="33" alt="image" src="https://github.com/user-attachments/assets/10881389-9df2-41e5-aea2-f9206e44c881" /> |

Creating a switch requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A pointer to a variable of type `int8_t`, which is used as the output of the switch (can be `NULL`)
- X coordinate
- Y coordinate
- Size (in coordinates)
```C
int8_t switchVar = 0;
turtle_tools_switch_t *switch = turtle_tools_switch_init("Switch", &switchVar, 0, 30, 10);
```

This will create a switch of the default style. To change the style to sideswipe, checkbox, or xbox, edit the switch's `style` field.
```C
int8_t sideswipe = 0, checkbox = 1, xbox = 1;
turtle_tools_switch_t *switch_sideswipe = turtle_tools_switch_init("Side Swipe", &sideswipe, 5, 15, 10);
turtle_tools_switch_t *switch_checkbox = turtle_tools_switch_init("Checkbox", &checkbox, 0, 0, 10);
turtle_tools_switch_t *switch_xbox = turtle_tools_switch_init("Xbox", &xbox, 0, -15, 10);
switch_sideswipe -> style = TT_SWITCH_STYLE_SIDESWIPE_LEFT;
switch_checkbox -> style = TT_SWITCH_STYLE_CHECKBOX;
switch_xbox -> style = TT_SWITCH_STYLE_XBOX;
```

The value of the `int8_t` pointed to by the `variable` parameter determines whether the switch appears flipped on initialisation. A value of `0` will cause the switch to be initialised with the switch to the left, and a non-zero value will cause the switch to be initialised with the switch to the right.

When the switch is clicked, the variable toggles between `0` and `1`, which correspond to left and right states of the switch. The variable can be read to determine the state of the switch. Additionally, the variable can be set to change the state of the switch.

Additionally, setting the value of the variable to `0` in the program by any means will toggle the switch to the left, and setting the value to a non-zero number will toggle the switch to the right.

# Dial

The dial comes in three styles.

| Default | Speedometer | Center |
| ------- | ----------- | ------ |
| <img width="97" height="101" alt="image" src="https://github.com/user-attachments/assets/a694a9a2-5692-4b2f-b80c-a2782454dc33" /> | <img width="110" height="116" alt="image" src="https://github.com/user-attachments/assets/62cc6a02-7a73-4d32-b85b-1cf91df1d451" /> | <img width="74" height="90" alt="image" src="https://github.com/user-attachments/assets/44831f69-645f-420c-9fe4-5a67b44d4ebd" /> |

Creating a dial requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A pointer to a variable of type `int32_t`, which is used as the output of the dial (can be `NULL`)
- A scaling scheme, either `TT_DIAL_LINEAR`, `TT_DIAL_LOG`, or `TT_DIAL_EXP`
- X coordinate (center)
- Y coordinate (center)
- Size (in coordinates)
- Lower bound (minimum value of the variable)
- Upper bound (maximum value of the variable)
- Display (printf format, can be `NULL`)
- Render Multiplier (scales the output variable for the display of the value of the dial)
```C
double dialVar = 0.0;
turtle_tools_dial_init("Dial", &dialVar, TT_DIAL_LINEAR, 0, 0, 10, 0, 1000, NULL, 1);
```

To change the style of the dial, edit the `style` field of the dial:
```C
turtle_tools_dial_t *dial = turtle_tools_dial_init("Dial", NULL, TT_DIAL_LINEAR, 0, 0, 10, 0, 1000, NULL, 1);
dial -> style = TT_DIAL_STYLE_SPEEDOMETER; // TT_DIAL_STYLE_SPEEDOMETER_CENTER
```
Note that the "Speedometer Center" style only really works if the dial's label is extremely short. Otherwise it will spill over the edge of the dial.

The dial reflects the value of the variable parameter. If you change the value through code, the dial will update to reflect the new value. The value of the variable is also changed by the user interacting with the dial itself.

The dial has a full 360 degree range, where the minimum and maximum positions are at the top of the dial. This cannot be changed currently.

The scaling scheme of the dial determines the change in the variable to dial theta function. Linear scaling has a constant theta to value ratio, exponential scaling has a lower theta to value near zero and a higher one near the max, and logarithmic scaling has a higher theta to value near zero and a lower one near the max.

The dial can also be right clicked to reset it to a default value which is the value of the variable when `turtle_tools_dial_init()` was called. You can also override the default value of the dial with the `defaultValue` field:
```C
turtle_tools_dial_t *dial = turtle_tools_dial_init("Dial", NULL, TT_DIAL_LINEAR, 0, 0, 10, 0, 1000, NULL, 1);
dial -> defaultValue = 500;
```

The value of the dial is displayed according to the `Display` argument of the `turtle_tools_dial_init` function. This can be left as `NULL` for default display, which displays the value of the dial multiplied by the `Render Multiplier` as an integer. The `Display` argument allows this to be customised.
```C
turtle_tools_dial_init("Dial", NULL, TT_DIAL_LINEAR, 0, 0, 10, 0, 1000, "%.1fmm", 1);
```

To turn off the display, input `0` to the `Render Multiplier`.

## Integrated Textbox

If you want your dial's value to be precisely editable by the user, you can turn on the dial's integrated textbox:
```C
turtle_tools_dial_t *dial = turtle_tools_dial_init("Dial", NULL, TT_DIAL_LINEAR, 0, 0, 10, 0, 1000, "%.1fmm", 1);
dial -> textbox = 1;
```

# Slider

The slider has two types: horizontal and vertical

| Horizontal | Vertical |
| ---------- | -------- |
| <img width="182" height="103" alt="image" src="https://github.com/user-attachments/assets/8f4d500b-cde3-423b-a48a-a3dca87aa3bc" /> | <img width="133" height="247" alt="image" src="https://github.com/user-attachments/assets/466fcc6a-a7e9-40b8-a74d-e3bbf125449b" /> |

The slider also has the "sideswipe" and "compact" styles for the respective types
| Sideswipe | Compact |
| --------- | ------- |
| <img width="400" height="60" alt="image" src="https://github.com/user-attachments/assets/e00a77a9-1edd-4869-97e5-98bcd468cd68" /> | <img width="79" height="319" alt="image" src="https://github.com/user-attachments/assets/ea45647a-174e-434f-8209-ecfae2c15ab1" /> | 

Creating a slider requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A pointer to a variable of type `double`, which is used as the output of the slider (can be `NULL`)
- A slider type of either `TT_SLIDER_TYPE_HORIZONTAL` or `TT_SLIDER_TYPE_VERTICAL`
- An alignment of either `TT_SLIDER_ALIGN_LEFT`, `TT_SLIDER_ALIGN_CENTER`, or `TT_SLIDER_ALIGN_RIGHT`
- X coordinate
- Y coordinate
- Size (in coordinates)
- Length (in coordinates)
- Lower bound (minimum value of the variable)
- Upper bound (maximum value of the variable)
- Render Factor (scales the output variable for the display of the value of the slider)
```C
double sliderVar = 0.0;
turtle_tools_slider_init("Slider", &sliderVar, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, 0, 0, 10, 50, 0, 255, 1);
```

To change to the sideswipe or compact styles, edit the `style` field of the slider:
```C
turtle_tools_slider_t *slider = turtle_tools_slider_init("Slider", &sliderVar, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, 0, 0, 10, 50, 0, 255, 1);
slider -> style = TT_SLIDER_STYLE_SIDESWIPE; // TT_SLIDER_STYLE_COMPACT
```

The slider works very similarly to the [dial](#dial). The value of the variable determines where along the length of the slider the dot resides. The slider also always rounds its variable to the nearest whole number and only displays whole numbers. Displaying of the numbers can be deactivated by setting the `Render Factor` parameter to `0`.

The slider can also be right clicked to reset it to a default value which is the value of the variable when `turtle_tools_slider_init()` was called. You can also override the default value of the slider with the `defaultValue` field:
```C
turtle_tools_slider_t *slider = turtle_tools_slider_init("Slider", &sliderVar, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, 0, 0, 10, 50, 0, 255, 1);
slider -> defaultValue = 128;
```

## Integrated Textbox

If you want your slider's value to be precisely editable by the user, you can turn on the slider's integrated textbox:
```C
turtle_tools_slider_t *slider = turtle_tools_slider_init("Slider", &sliderVar, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, 0, 0, 10, 50, 0, 255, 1);
slider -> textbox = 1;
```

# Scrollbar

The scrollbar can be though of as a special type of slider where the slider dot is replaced with a bar. The scrollbar variable also always ranges from `0` to `100`.

| Horizontal | Vertical |
| ---------- | -------- |
| <img width="798.5" height="18.5" alt="image" src="https://github.com/user-attachments/assets/c3fe5da4-f446-406b-9e1e-ccee7cae4d13" /> | <img width="17.5" height="471" alt="image" src="https://github.com/user-attachments/assets/04a3305c-52f3-4f39-8d5a-f0c6767c9b6d" /> |

Creating a scrollbar requires the following parameters:
- A pointer to a variable of type `double`, which is used as the output of the scrollbar (can be `NULL`)
- X coordinate
- Y coordinate
- Size (in coordinates)
- Length (in coordinates)
- Bar Percentage (a value between 0 and 100 which determines the percentage of the total length taken by the scrollbar bar)
```C
double scrollbarVarY = 0.0;
turtle_tools_scrollbar_init(&scrollbarVarY, TT_SCROLLBAR_VERTICAL, 310, 0, 10, 320, 33);
```

There's probably some formula to determine the `Bar Percentage` for typical scrollbars, but I don't know what it is so it's just a user-set parameter.

By default the scrollbar doesn't do anything except change the value of the output variable. You are responsible for turning that value into a scrolling mechanic. The scrollbar also does not by default interact with the scroll wheel. See the [turtle.c example](https://github.com/Known4225/turtle/blob/main/turtle.c) for code on how to make a working scrolling mechanic with scrollbar and scroll wheel integration.

# Context

The context menu is a unique element. It works like a static standalone dropdown and it's typically used as a menu that pops up by right clicking a space or element.

| Default |
| ------- |
| <img width="171" height="382" alt="image" src="https://github.com/user-attachments/assets/a8b9f99d-4a26-4f8b-b5f5-1775bb82ed47" /> |

Creating a context requires the following parameters:
- A list of options (a [list](https://github.com/Known4225/turtle/wiki/List) of all strings)
- A pointer to a variable of type `int32_t`, which is used as the output of the context (can be `NULL`)
- X coordinate
- Y coordinate
- size (in coordinates)

```C
list_t *contextOptions = list_init();
list_append(contextOptions, (unitype) "Button", 's');
list_append(contextOptions, (unitype) "Switch", 's');
list_append(contextOptions, (unitype) "Dial", 's');
list_append(contextOptions, (unitype) "Slider", 's');
list_append(contextOptions, (unitype) "Scrollbar", 's');
list_append(contextOptions, (unitype) "Context", 's');
list_append(contextOptions, (unitype) "Dropdown", 's');
list_append(contextOptions, (unitype) "Textbox", 's');
int32_t contextVar = -1;
turtle_tools_context_t *context = turtle_tools_context_init(contextOptions, &contextVar, 0, 0, 10);
context -> enabled = TT_ELEMENT_HIDE;
...
/* in main loop */
if (turtleMouseRight()) {
    if (keys[1] == 0) {
        keys[1] = 1;
        context -> enabled = TT_ELEMENT_ENABLED;
        context -> x = turtle.mouseX;
        context -> y = turtle.mouseY;
    }
} else {
    keys[1] = 0;
}
if (contextVar >= 0) {
    if (contextVar == 0) {
        /* "Button" selected */
    }
    if (contextVar == 0) {
        /* "Switch" selected */
    }
    ...
    context -> enabled = TT_ELEMENT_HIDE;
    contextVar = -1;
}
```

See [turtle.c](https://github.com/Known4225/turtle/blob/main/turtle.c) for an example of how a right click context is implemented.

# Dropdown

The dropdown has only one style

| Default |
| ------- |
| <img width="176" height="326" alt="image" src="https://github.com/user-attachments/assets/1fb62a98-d528-4773-a195-218052cc7bdc" /> |

Creating a dropdown requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A list of options (a [list](https://github.com/Known4225/turtle/wiki/List) of all strings)
- A pointer to a variable of type `int32_t`, which is used as the output of the dropdown (can be `NULL`)
- An alignment of either `TT_DROPDOWN_ALIGN_LEFT`, `TT_DROPDOWN_ALIGN_CENTER`, or `TT_DROPDOWN_ALIGN_RIGHT`
- X coordinate
- Y coordinate
- Size (in coordinates)
```C
list_t *sources = list_init();
int32_t sourceIndex = 0;
list_append(sources, (unitype) "None", 's');
list_append(sources, (unitype) "SP932", 's');
list_append(sources, (unitype) "SP932U", 's');
list_append(sources, (unitype) "SP928", 's');
list_append(sources, (unitype) "SP1203", 's');
list_append(sources, (unitype) "SP-1550M", 's');
turtle_tools_dropdown_init("Source", sources, &sourceIndex, TT_DROPDOWN_ALIGN_LEFT, 0, 0, 10);
```

The dropdown allows the user to pick between the strings in the list parameter. The output of the user's selection is an index of the list in the variable parameter. The variable parameter can also be changed by the code to change which item of the dropdown is displayed.

# Textbox

The textbox comes in one style

| Default |
| ------- |
| <img width="290" height="62" alt="image" src="https://github.com/user-attachments/assets/8191364e-b7bf-4ba8-b2da-5ce021879b70" /> |

Creating a dropdown requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A buffer for the text (can be `NULL` for automatic malloc), must exceed maximum number of characters
- A maximum number of characters allowed in the textbox
- X coordinate
- Y coordinate
- Size (in coordinates)
- Length (in coordinates)
```C
turtle_tools_textbox_t *textbox = turtle_tools_textbox_init("Textbox", NULL, 128, -50, -110, 10, 100);
```

To access the text from the textbox, read from the character array `textbox -> text`, which is a standard null-terminated C string.

The textbox does not yet support highlighting, copy pasting, or cursor changing. I plan to add highlighting but the others are not planned as they would require [osTools](https://github.com/Known4225/turtle/wiki/OsTools) integration with turtle_tools and I would like to keep those modules separate.

# Reader

The reader comes in two forms: Variable and List readers

| Variable | List |
| -------- | ---- |
| <img width="222" height="63" alt="Screenshot 2026-05-18 160133" src="https://github.com/user-attachments/assets/fcd3f03b-f99f-4a3c-808a-787b96c7fd42" /> | <img width="292" height="496" alt="Screenshot 2026-05-18 160109" src="https://github.com/user-attachments/assets/2b1a8021-d638-4c75-9345-e9a21dab5df6" /> |

Design inspiration from [scratch](https://scratch.mit.edu).

Creating a reader requires the following parameters:
- A label (string) (can be `NULL` for no label)
- A pointer to a variable of type `unitype`, which the reader will display
- A character denoting the type of the unitype (use the [unitype list type enum](https://github.com/Known4225/turtle/wiki/List#basic-functionality))
- X coordinate
- Y coordinate
- size (in coordinates)
```C
/* create a reader for an integer */
turtle_tools_reader_t *variableReader = turtle_tools_reader_init("tick", (unitype *) &tick, 'i', -315, 155, 10);
/* create a reader for a list */
turtle_tools_reader_t *listReader = turtle_tools_reader_init("Sources", (unitype *) &sources, 'r', -315, 95, 10);
```

The reader elements are unique in that they are intended to be used for debugging purposes, allowing the developer to see the value of a variable live while the program is running. To facilitate this, the reader elements are movable by dragging them around the screen, and the list reader can also be resized.