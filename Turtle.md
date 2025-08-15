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

[image]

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

# Examples

See [turtle examples]() for a more complete list.

Drawing with mouse example:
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

