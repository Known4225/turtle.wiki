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

