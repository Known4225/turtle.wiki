The turtle module is the basic functionality for all turtle libraries, defined in [turtle.h](https://github.com/Known4225/turtle/blob/development/include/turtle.h). When you include this module, you get a turtle.

Unlike the [list module](https://github.com/Known4225/turtle/wiki/List), you're only meant to have one turtle. All turtle functions will act on this one global turtle. This turtle is called `turtle` in the code.

# Creating a window
The turtle module and libraries uses the open source library [glfw](https://www.glfw.org/) under the hood to create and manage the window. GLFW is a fantastic cross-platform windowing library that gives us a simple way to control our window. Turtle does have dedicated `turtle_create_window()` and `turtle_create_window_icon()` functions that more or less wrap the following code, but if you wish to have more manual control over the window I would recommending using GLFW directly:

```C
/* Initialise glfw */
if (!glfwInit()) {
    return -1;
}
glfwWindowHint(GLFW_SAMPLES, 4); // MSAA (Anti-Aliasing) with 4 samples (must be done before window is created)

/* Create a windowed mode window and its OpenGL context */
const GLFWvidmode *monitorSize = glfwGetVideoMode(glfwGetPrimaryMonitor());
int32_t windowHeight = monitorSize -> height;
GLFWwindow *window = glfwCreateWindow(windowHeight * 16 / 9, windowHeight, "turtle demo", NULL, NULL);
if (!window) {
    glfwTerminate();
    return -1;
}
glfwMakeContextCurrent(window);
glfwSetWindowSizeLimits(window, windowHeight * 16 / 9 * 0.4, windowHeight * 0.4, windowHeight * 16 / 9, windowHeight);

/* initialise turtle */
turtle_init(window, -320, -180, 320, 180);
glfwSetWindowSize(window, windowHeight * 16 / 9 * 0.85, monitorSize -> height * 0.85); // doing it this way ensures the window spawns in the top left of the monitor and fixes resizing limits
```

This specific code will create a window with a 16 by 9 aspect ratio with a height set to 85% the height of your primary monitor (whatever GLFW determines your primary monitor to be). We've given it the title "turtle demo" and created in in windowed mode. For more documentation and customisation of window creating, see [GLFW's documentation](https://www.glfw.org/documentation.html).

Alternatively, you can use the `turtle_create_window()` and `turtle_create_window_icon()` functions. Note that `turtle_create_window_icon()` will only work if textures are enabled.

```C
/* create window */
GLFWwindow *window = turtle_create_window_icon(TURTLE_WINDOW_DEFAULT_WIDTH, TURTLE_WINDOW_DEFAULT_HEIGHT, "turtle demo", "images/thumbnail.png");
if (window == NULL) {
    return -1; // failed to create window
}

/* initialise turtle */
turtle_set_resize_mode(TURTLE_RESIZE_MODE_PAD); // change to TURTLE_RESIZE_MODE_STRETCH to have content stretch when resized
turtle_init(window, -320, -180, 320, 180);
```

The default width and height options will create a 16 by 9 aspect ratio window that is 80% the height of the monitor. You can also use `TURTLE_WINDOW_MONITOR_WIDTH` and `TURTLE_WINDOW_MONITOR_HEIGHT` to make a 16 by 9 window that is 100% the height of the monitor. Note that these constants are special values that tell the function to create the window this way, so doing `TURTLE_WINDOW_MONITOR_WIDTH * 0.9` will not work.

# Turtle Coordinates

In the window creating example, we initialised turtle with the GLFW window as well as the coordinate bounds `-320, -180, 320, 180`. This means that we've created a canvas with this coordinate system:

<img width="768" height="432" alt="image" src="https://github.com/user-attachments/assets/a5bd4e98-5f14-47e5-a81d-3fb0fc4babc7" />

All turtle functions will use this coordinate system, and it won't change if the window is resized. If you want to create a typical coordinate system with `(-1, -1)` at the top left and `(1, 1)` at the bottom right, initialise turtle with `turtle_init(window, -1, 1, 1, -1);`. For the rest of the examples, I'll be using this 640x360 coordinate canvas with `(0, 0)` as the center.

# Drawing

Turtle's drawing system comes in two main forms. We'll discuss the default path-based way to draw first. Just like [python turtle](https://docs.python.org/3/library/turtle.html), the turtle module functions like a physical object that moves around and leaves a trail behind it. You can't see the actual turtle - it's not a real entity, but you can control where it goes and leaves a path.

First we'll set the path color and size, and then we'll draw a line from `(0, 0)` to `(50, 50)`
```C
turtle_pen_color(255, 0, 0); // set pen color to red
turtle_pen_size(5); // set pen size to 5
turtle_goto(0, 0); // set the turtle's coordinates to 0, 0
turtle_pen_down(); // start drawing
turtle_goto(50, 50); // set the turtle's coordinates to 0, 0
turtle_pen_up(); // stop drawing
turtle_update(); // update the screen
turtle_main_loop(); // keep the window alive
```
The size function, like all turtle functions, uses the coordinate system. So our path is 5 coordinates wide.

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/601a4211-4298-4104-8e92-eeeca6eac625" />

Believe it or not, you now have the ability to draw anything.

# Mouse and keyboard

Turtle also supports mouse and keyboard input through a very simple interface. Call the function `turtle_get_mouse_coordinates(NULL, NULL)` to get the mouse coordinates in variables `turtle.mouseX` and `turtle.mouseY`.

```C
while (turtle.close == 0) {
    turtle_get_mouse_coordinates(NULL, NULL);
    printf("%lf %lf\n", turtle.mouseX, turtle.mouseY);
    turtle_update();
}
```

You can also ask if a mouse or keyboard button is being pressed using the `turtle_mouse_left()` and `turtle_key_pressed()`. These functions return a `1` if the button is being pressed and a `0` if they aren't. The `turtle_key_pressed()` function uses the [GLFW key macros](https://www.glfw.org/docs/3.3/group__keys.html).

```C
while (turtle.close == 0) {
    if (turtle_mouse_left()) {
        printf("Left mouse pressed\n");
    }
    if (turtle_key_pressed(GLFW_KEY_SPACE)) {
        printf("Space key pressed\n");
    }
    turtle_update();
}
```

There are additional functions for right mouse button `turtle_mouse_right()` and middle mouse button `turtle_mouse_middle()`. You can also use detect the scroll wheel `turtle_mouse_wheel()`, note that `turtle_mouse_wheel()` returns the scroll wheel's difference from the **last** time you called it. That means if you call this function twice in a row it will always return 0 on the second call. To get around this, store the value of this function in a variable every tick.

```C
while (turtle.close == 0) {
    if (turtle_mouse_right()) {
        printf("Right mouse pressed\n");
    }
    if (turtle_mouse_middle()) {
        printf("Middle mouse pressed\n");
    }
    double wheel = turtle_mouse_wheel();
    if (wheel != 0) {
        printf("%lf\n", wheel);
    }
    turtle_update();
}
```

# Textures

Turtle has some support for loading and displaying images, but texture features have to be explicitly enabled. If you're building with the library, then textures are already enabled.

If you're building from source instead, add `#define TURTLE_ENABLE_TEXTURES` above the `#define TURTLE_IMPLEMENTATION` line in your code.

To load and display a texture, use the functions `turtle_texture_load()` and `turtle_texture()`

```C
turtle_texture_t empvImage = turtle_texture_load("images/EMPV.png");
while (turtle.close == 0) {
    turtle_clear(); // clear the screen
    turtle_texture(empvImage, -144, -81, 144, 81, 0); // draw texture
    turtle_update(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
    tick++;
}
```

<img width="768" height="446" alt="image" src="https://github.com/user-attachments/assets/c96c2cc1-c9fe-44e9-96f6-a710a03bf302" />

The `turtle_texture_load` function uses [`stb_image`](https://github.com/nothings/stb/blob/master/stb_image.h) under the hood. This means that all image formats supported by `stb_image` should work.

The `turtle_texture` function creates a rectangle image to map the texture on to. The texture will stretch to fit the dimensions of the rectangle. You can also rotate the texture with the `rot` parameter (0 is not rotated, 90 is rotated clockwise, angle is in degrees using a bearing system).

You can also free a texture using `turtle_texture_unload()`

```C
turtle_texture_unload(empvImage);
```

This will effectively free the image and disable the handle. You cannot render a texture that has been unloaded.

# Examples

See [turtle examples](https://github.com/Known4225/turtle/wiki/Examples#turtle-examples) for a more complete list.

## Drawing with mouse example:
See the full source code [here](https://github.com/Known4225/turtle/wiki/Examples#drawing-with-mouse).
```C
uint32_t tps = 60; // ticks per second (locked to fps in this case)
uint64_t tick = 0; // count number of ticks since application started
clock_t start, end;

turtle_pen_color(0, 0, 0); // set color to black
turtle_pen_size(10); // set size to 10

while (turtle.close == 0) {
    start = clock();
    turtle_get_mouse_coordinates(NULL, NULL);
    turtle_goto(turtle.mouseX, turtle.mouseY);
    if (turtle_mouse_left()) {
        turtle_pen_down();
    } else {
        turtle_pen_up();
    }
    turtle_update(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
    tick++;
}
turtle_free();
```

<img width="768" height="446" alt="image" src="https://github.com/user-attachments/assets/f0b00c13-9d83-49d9-a17c-6a42cc604bd0" />

## Moving circle with arrow keys example:
See the full source code [here](https://github.com/Known4225/turtle/wiki/Examples#moving-circle-with-arrow-keys).
```C
uint32_t tps = 60; // ticks per second (locked to fps in this case)
uint64_t tick = 0; // count number of ticks since application started
clock_t start, end;

turtle_pen_color(0, 0, 0); // set color to black
turtle_pen_size(50); // set size to 10
double ballX = 0;
double ballY = 0;
double ballSpeed = 5.0;

while (turtle.close == 0) {
    start = clock();
    if (turtle_key_pressed(GLFW_KEY_UP)) {
        ballY += ballSpeed;
    }
    if (turtle_key_pressed(GLFW_KEY_DOWN)) {
        ballY -= ballSpeed;
    }
    if (turtle_key_pressed(GLFW_KEY_RIGHT)) {
        ballX += ballSpeed;
    }
    if (turtle_key_pressed(GLFW_KEY_LEFT)) {
        ballX -= ballSpeed;
    }
    turtle_clear(); // clear the screen
    turtle_goto(ballX, ballY);
    turtle_pen_down();
    turtle_pen_up();
    turtle_update(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
    tick++;
}
turtle_free();
```

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/38b1bedf-119c-40ba-94ac-77640cb9f071" />

# Alternate drawing methods

As a convenience feature, I have added the ability to directly draw simple filled shapes to the screen. These come in the form of `turtle_triangle()`, `turtle_rectangle()`, `turtle_circle()`, and `turtle_quad()`. Note that triangles, rectangles, and quads require direct coordinates to all of their points (rather than width and height). Rectangle is a special form of quad that only requires the two corner points (and assumes that the sides of the rectangle align with the X/Y axis). And circle requires an X, Y and radius parameter.

```C
turtle_pen_color(0, 255, 255);
turtle_triangle(-20, 20, -180, 20, -100, 140);
turtle_pen_color(255, 0, 255);
turtle_rectangle(20, 20, 140, 140);
turtle_pen_color(255, 255, 0);
turtle_circle(-100, -80, 80);
turtle_pen_color(0, 0, 0);
turtle_quad(10, -10, 140, -20, 140, -120, 20, -140);
turtle_main_loop();
```

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/bdc48205-fcb7-4cfe-991c-ad228b245818" />


# All Functions

Initialise turtle:
```C
void turtle_init(GLFWwindow *window, int32_t minX, int32_t minY, int32_t maxX, int32_t maxY);
```

Clear the screen:
```C
void turtle_clear();
```

Set the background color:
```C
void turtle_background_color(uint8_t r, uint8_t g, uint8_t b);
```

Set the pen size (coordinates):
```C
void turtle_pen_size(double size);
```

Set the pen color (0-255 scale):
```C
void turtle_pen_color(uint8_t r, uint8_t g, uint8_t b);
```

Set the pen color with transparency (0 is no transparency, 255 is fully transparent):
```C
void turtle_pen_color_alpha(uint8_t r, uint8_t g, uint8_t b, uint8_t a);
```

Set the turtle position (coordinates):
```C
void turtle_goto(double x, double y);
```

Start drawing:
```C
void turtle_pen_down();
```

Stop drawing:
```C
void turtle_pen_up();
```

Set the pen shape ("circle", "square", "triangle", "none", or "connected"):
```C
void turtle_pen_shape(char *selection);
```

Get the mouse coordinates (returns to `turtle.mouseX` and `turtle.mouseY` as well as *mouseX and *mouseY):
```C
void turtle_get_mouse_coordinates(double *mouseX, double *mouseY);
```

Detect left mouse button (returns `0` if not clicked, returns non-zero if clicked):
```C
int8_t turtle_mouse_left();
```

Detect right mouse button:
```C
int8_t turtle_mouse_right();
```

Detect middle mouse button:
```C
int8_t turtle_mouse_middle();
```

Detect scroll wheel (returns change since last call):
```C
double turtle_mouse_wheel();
```

Detect key (using [GLFW key macros](https://www.glfw.org/docs/3.3/group__keys.html)):
```C
int8_t turtle_key_pressed(int32_t key);
```

Set world coordinates (not recommended to change coordinates while a program is running):
```C
void turtle_set_world_coordinates(double leftX, double bottomY, double rightX, double topY);
```

Place circle:
```C
void turtle_circle(double x, double y, double radius);
void turtle_circle_color(double x, double y, double radius, uint8_t r, uint8_t g, uint8_t b, uint8_t a);
```

Place triangle:
```C
void turtle_triangle(double x1, double y1, double x2, double y2, double x3, double y3);
void turtle_triangle_color(double x1, double y1, double x2, double y2, double x3, double y3, uint8_t r, uint8_t g, uint8_t b, uint8_t a);
```

Place rectangle:
```C
void turtle_rectangle(double x1, double y1, double x2, double y2);
void turtle_rectangle_color(double x1, double y1, double x2, double y2, uint8_t r, uint8_t g, uint8_t b, uint8_t a);
```

Place quadrilateral:
```C
void turtle_quad(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4);
void turtle_quad_color(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, uint8_t r, uint8_t g, uint8_t b, uint8_t a);
```

Load texture:
```C
/* load a png, jpg, or bmp to GPU memory as a texture */
turtle_texture_t turtle_texture_load(char *filename);

/* load data from an array - supported encodings: GL_RGB, GL_RGBA, GL_BGR, GL_BGRA, GL_RED, GL_GREEN, GL_BLUE, GL_ALPHA */
turtle_texture_t turtle_texture_load_array(uint8_t *array, uint32_t width, uint32_t height, uint32_t encoding);
```

Unload texture:
```C
int32_t turtle_texture_unload(turtle_texture_t texture);
int32_t turtle_texture_unload_all();
```

Place texture:
```C
void turtle_texture(turtle_texture_t texture, double x1, double y1, double x2, double y2, double rot);
void turtle_texture_color(turtle_texture_t texture, double x1, double y1, double x2, double y2, double rot, uint8_t r, uint8_t g, uint8_t b);
```

Replace texture data:
```C
/* replace a texture with new data from a png, jpg, or bmp */
int32_t turtle_texture_replace(turtle_texture_t texture, char *filename);

/* replace a texture with new data from an array - supported encodings: GL_RGB, GL_RGBA, GL_BGR, GL_BGRA, GL_RED, GL_GREEN, GL_BLUE, GL_ALPHA */
int32_t turtle_texture_replace_array(turtle_texture_t texture, uint8_t *array, uint32_t width, uint32_t height, uint32_t encoding);
```

Set the circle precision (how many sides a circle with diameter in coordinates equal to the mathematical constant `e`, sides of a rendered circle scales with the logarithm of the diameter):
```C
void turtle_pen_prez(double prez);
```

Update the screen:
```C
void turtle_update();
```

Keep window alive until closed:
```C
void turtle_main_loop();
```

Free all turtle data:
```C
void turtle_free();
```

