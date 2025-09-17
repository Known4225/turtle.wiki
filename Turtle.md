The turtle module is the basic functionality for all turtle libraries, defined in [turtle.h](https://github.com/Known4225/turtle/blob/development/include/turtle.h). When you include this module, you get a turtle.

Unlike the [list module](https://github.com/Known4225/turtle/wiki/List), you're only meant to have one turtle. All turtle functions will act on this one global turtle. This turtle is called `turtle` in the code.

# Creating a window
The turtle module and libraries uses the open source library [glfw](https://www.glfw.org/) under the hood to create and manage the window. GLFW is a fantastic cross-platform windowing library that gives us a simple way to control our window. Because it's so good, I chose not to wrap GLFW's interface into turtle. But we'll need this code to create a window and initialise turtle within it. I would recommend putting this in your C `main` function:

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
turtleInit(window, -320, -180, 320, 180);
glfwSetWindowSize(window, windowHeight * 16 / 9 * 0.85, monitorSize -> height * 0.85); // doing it this way ensures the window spawns in the top left of the monitor and fixes resizing limits
```

This specific code will create a window with a 16 by 9 aspect ratio with a height set to 85% the height of your primary monitor (whatever GLFW determines your primary monitor to be). We've given it the title "turtle demo" and created in in windowed mode. For more documentation and customisation of window creating, see [GLFW's documentation](https://www.glfw.org/documentation.html).

# Turtle Coordinates

In the window creating example, we initialised turtle with the GLFW window as well as the coordinate bounds `-320, -180, 320, 180`. This means that we've created a canvas with this coordinate system:

<img width="768" height="432" alt="image" src="https://github.com/user-attachments/assets/a5bd4e98-5f14-47e5-a81d-3fb0fc4babc7" />

All turtle functions will use this coordinate system, and it won't change if the window is resized. If you want to create a typical openGL coordinate system with `(-1, -1)` at the top left and `(1, 1)` at the bottom right, initialise turtle with `turtleInit(window, -1, 1, 1, -1);`. For the rest of the examples, I'll be using this 640x360 coordinate canvas with `(0, 0)` as the center.

# Drawing

Turtle's drawing system comes in two main forms. We'll discuss the default path-based way to draw first. Just like [python turtle](https://docs.python.org/3/library/turtle.html), the turtle module functions like a physical object that moves around and leaves a trail behind it. You can't see the actual turtle - it's not a real entity, but you can control where it goes and leaves a path.

First we'll set the path color and size, and then we'll draw a line from `(0, 0)` to `(50, 50)`
```C
turtlePenColor(255, 0, 0); // set pen color to red
turtlePenSize(5); // set pen size to 5
turtleGoto(0, 0); // set the turtle's coordinates to 0, 0
turtlePenDown(); // start drawing
turtleGoto(50, 50); // set the turtle's coordinates to 0, 0
turtlePenUp(); // stop drawing
turtleUpdate(); // update the screen
turtleMainLoop(); // keep the window alive
```
The size function, like all turtle functions, uses the coordinate system. So our path is 5 coordinates wide.

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/601a4211-4298-4104-8e92-eeeca6eac625" />

Believe it or not, you now have the ability to draw anything.

# Mouse and keyboard

Turtle also supports mouse and keyboard input through a very simple interface. Call the function `turtleGetMouseCoords()` to get the mouse coordinates in variables `turtle.mouseX` and `turtle.mouseY`.

```C
while (turtle.close == 0) {
    turtleGetMouseCoords();
    printf("%lf %lf\n", turtle.mouseX, turtle.mouseY);
    turtleUpdate();
}
```

You can also ask if a mouse or keyboard button is being pressed using the `turtleMouseDown()` and `turtleKeyPressed()`. These functions return a `1` if the button is being pressed and a `0` if they aren't. The `turtleKeyPressed()` function uses the [GLFW key macros](https://www.glfw.org/docs/3.3/group__keys.html).

```C
while (turtle.close == 0) {
    if (turtleMouseDown()) {
        printf("Left mouse pressed\n");
    }
    if (turtleKeyPressed(GLFW_KEY_SPACE)) {
        printf("Space key pressed\n");
    }
    turtleUpdate();
}
```

There are additional functions for right mouse button `turtleMouseRight()` and middle mouse button `turtleMouseMiddle()`. You can also use detect the scroll wheel `turtleMouseWheel()`, note that `turtleMouseWheel()` returns the scroll wheel's difference from the **last** time you called it. That means if you call this function twice in a row it will always return 0 on the second call. To get around this, store the value of this function in a variable every tick.

```C
while (turtle.close == 0) {
    if (turtleMouseRight()) {
        printf("Right mouse pressed\n");
    }
    if (turtleMouseMiddle()) {
        printf("Middle mouse pressed\n");
    }
    double wheel = turtleMouseWheel();
    if (wheel != 0) {
        printf("%lf\n", wheel);
    }
    turtleUpdate();
}
```

# Textures

Turtle has some support for loading and displaying images, but texture features have to be explicitly enabled. If you're building with the library, you just have to swap out the `-lturtle` flag with `-lturtletextures`.

```
> gcc turtle.c -L./Windows -lturtletextures -lglfw3 -lopengl32 -lgdi32 -lglad -lole32 -luuid -lwsock32 -lWs2_32 -DOS_WINDOWS -O3 -o turtle.exe
```

If you're building from source instead, add `#define TURTLE_ENABLE_TEXTURES` next to the `#define TURTLE_IMPLEMENTATION` line in your code.

To load and display a texture, use the functions `turtleTextureLoad()` and `turtleTexture()`

```C
turtle_texture_t empvImage = turtleTextureLoad("images/EMPV.png");
while (turtle.close == 0) {
    turtleClear(); // clear the screen
    turtleTexture(empvImage, -144, -81, 144, 81, 0, 255, 255, 255); // draw texture
    turtleUpdate(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
    tick++;
}
```

<img width="768" height="446" alt="image" src="https://github.com/user-attachments/assets/c96c2cc1-c9fe-44e9-96f6-a710a03bf302" />

The `turtleTextureLoad` function uses [`stb_image`](https://github.com/nothings/stb) under the hood. This means that all image formats supported by `stb_image` should work.

The `turtleTexture` function creates a rectangle image to map the texture on to. The texture will stretch to fit the dimensions of the rectangle. You can also rotate the texture with the `rot` parameter (0 is not rotated, angle is in degrees using a bearing system). The `color` parameters (r, g, and b) should be set to `255` to display the image normally. I'm honestly probably going to remove them because who wants to only render the red parts of an image.

You can also free a texture using `turtleTextureUnload()`

```C
turtleTextureUnload(empvImage);
```

This will effectively free the image and disable the handle. You cannot render a texture that has been unloaded.

The `turtle_texture_t` struct include the image's original width and height in pixels as well as an id that is used as a handle for turtle's texture functions.

# Examples

See [turtle examples](https://github.com/Known4225/turtle/wiki/Examples#turtle-examples) for a more complete list.

## Drawing with mouse example:
See the full source code [here](https://github.com/Known4225/turtle/wiki/Examples#drawing-with-mouse).
```C
uint32_t tps = 60; // ticks per second (locked to fps in this case)
uint64_t tick = 0; // count number of ticks since application started
clock_t start, end;

turtlePenColor(0, 0, 0); // set color to black
turtlePenSize(10); // set size to 10

while (turtle.close == 0) {
    start = clock();
    turtleGetMouseCoords();
    turtleGoto(turtle.mouseX, turtle.mouseY);
    if (turtleMouseDown()) {
        turtlePenDown();
    } else {
        turtlePenUp();
    }
    turtleUpdate(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
    tick++;
}
turtleFree();
glfwTerminate();
```

<img width="768" height="446" alt="image" src="https://github.com/user-attachments/assets/f0b00c13-9d83-49d9-a17c-6a42cc604bd0" />

## Moving circle with arrow keys example:
See the full source code [here](https://github.com/Known4225/turtle/wiki/Examples#moving-circle-with-arrow-keys).
```C
uint32_t tps = 60; // ticks per second (locked to fps in this case)
uint64_t tick = 0; // count number of ticks since application started
clock_t start, end;

turtlePenColor(0, 0, 0); // set color to black
turtlePenSize(50); // set size to 10
double ballX = 0;
double ballY = 0;
double ballSpeed = 5.0;

while (turtle.close == 0) {
    start = clock();
    if (turtleKeyPressed(GLFW_KEY_UP)) {
        ballY += ballSpeed;
    }
    if (turtleKeyPressed(GLFW_KEY_DOWN)) {
        ballY -= ballSpeed;
    }
    if (turtleKeyPressed(GLFW_KEY_RIGHT)) {
        ballX += ballSpeed;
    }
    if (turtleKeyPressed(GLFW_KEY_LEFT)) {
        ballX -= ballSpeed;
    }
    turtleClear(); // clear the screen
    turtleGoto(ballX, ballY);
    turtlePenDown();
    turtlePenUp();
    turtleUpdate(); // update the screen
    end = clock();
    while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
        end = clock();
    }
    tick++;
}
turtleFree();
glfwTerminate();
```

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/38b1bedf-119c-40ba-94ac-77640cb9f071" />

# Alternate drawing methods

As a convenience feature, I have added the ability to directly draw simple filled shapes to the screen. These come in the form of `turtleTriangle()`, `turtleRectangle()`, `turtleCircle()`, and `turtleQuad()`. Note that triangles, rectangles, and quads require direct coordinates to all of their points (rather than width and height). Rectangle is a special form of quad that only requires the two corner points (and assumes that the sides of the rectangle align with the X/Y axis). And circle requires an X, Y and radius parameter.

```C
turtlePenColor(0, 255, 255);
turtleTriangle(-20, 20, -180, 20, -100, 140);
turtlePenColor(255, 0, 255);
turtleRectangle(20, 20, 140, 140);
turtlePenColor(255, 255, 0);
turtleCircle(-100, -80, 80);
turtlePenColor(0, 0, 0);
turtleQuad(10, -10, 140, -20, 140, -120, 20, -140);
turtleMainLoop();
```

<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/bdc48205-fcb7-4cfe-991c-ad228b245818" />


# All Functions

Initialise turtle:
```C
void turtleInit(GLFWwindow *window, int32_t minX, int32_t minY, int32_t maxX, int32_t maxY);
```

Clear the screen:
```C
void turtleClear();
```

Set the background color:
```C
void turtleBgColor(double r, double g, double b);
```

Set the pen size (coordinates):
```C
void turtlePenSize(double size);
```

Set the pen color (0-255 scale):
```C
void turtlePenColor(double r, double g, double b);
```

Set the pen color with transparency (0 is no transparency, 255 is fully transparent):
```C
void turtlePenColorAlpha(double r, double g, double b, double a);
```

Set the turtle position (coordinates):
```C
void turtleGoto(double x, double y);
```

Start drawing:
```C
void turtlePenDown();
```

Stop drawing:
```C
void turtlePenUp();
```

Set the pen shape ("circle", "square", "triangle", "none", or "connected"):
```C
void turtlePenShape(char *selection);
```

Get the mouse coordinates (returns to `turtle.mouseX` and `turtle.mouseY`):
```C
void turtleGetMouseCoords();
```

Detect left mouse button (returns `0` if not clicked, returns non-zero if clicked):
```C
int8_t turtleMouseDown();
```

Detect right mouse button:
```C
int8_t turtleMouseRight();
```

Detect middle mouse button:
```C
int8_t turtleMouseMiddle();
```

Detect scroll wheel (returns change since last call):
```C
double turtleMouseWheel();
```

Detect key (using [GLFW key macros](https://www.glfw.org/docs/3.3/group__keys.html)):
```C
int8_t turtleKeyPressed(int32_t key);
```

Set world coordinates (not recommended to change coordinates while a program is running):
```C
void turtleSetWorldCoordinates(double leftX, double bottomY, double rightX, double topY);
```

Place circle:
```C
void turtleCircle(double x, double y, double radius);
```

Place triangle:
```C
void turtleTriangle(double x1, double y1, double x2, double y2, double x3, double y3);
```

Place rectangle:
```C
void turtleRectangle(double x1, double y1, double x2, double y2);
```

Place quadrilateral:
```C
void turtleQuad(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4);
```

Set the circle precision (how many sides a circle with diameter in coordinates equal to the mathematical constant `e`, sides of a rendered circle scales with the logarithm of the diameter):
```C
void turtlePenPrez(double prez);
```

Update the screen:
```C
void turtleUpdate();
```

Keep window alive until closed:
```C
void turtleMainLoop();
```

Free all turtle data:
```C
void turtleFree();
```

