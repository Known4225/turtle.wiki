For an example of all of turtle's features, see the [turtle example project in the repository](https://github.com/Known4225/turtle/blob/main/turtle.c).

This page contains the full source code for examples using turtle's features. See [this](https://github.com/Known4225/turtle/wiki/Building-a-project-with-turtle) page to learn how to build and run a project.

- [list examples](#list-examples)
- [turtle examples](#turtle-examples)
- [turtle_text examples](#turtle-text-examples)
- [turtle_tools examples](#turtle-tools-examples)
- [os_tools examples](#os-tools-examples)

# List Examples

## Generating prime numbers:
```C
#define TURTLE_IMPLEMENTATION // exclude this line if compiling with -lturtle
#include "turtle.h"

int main(int argc, char *argv[]) {
    int32_t numberOfPrimes = 100;
    list_t *primes = list_init();
    list_append(primes, (unitype) 2, 'i');
    int32_t checkNumber = 3;
    while (primes -> length < numberOfPrimes) {
        int8_t isPrime = 1;
        for (int32_t j = 0; j < primes -> length; j++) {
            if (primes -> data[j].i > sqrt(checkNumber)) {
                break;
            }
            if (checkNumber % primes -> data[j].i == 0) {
                isPrime = 0;
                break;
            }
        }
        if (isPrime) {
            list_append(primes, (unitype) checkNumber, 'i');
        }
        checkNumber++;
    }
    list_print(primes);
}
```

# Turtle Examples

## Drawing with Mouse:
```C
#define TURTLE_IMPLEMENTATION // exclude this line if compiling with -lturtle
#include "turtle.h"
#include <time.h>

int main(int argc, char *argv[]) {
    /* Initialise window */
    GLFWwindow *window = turtle_create_window(TURTLE_WINDOW_DEFAULT_WIDTH, TURTLE_WINDOW_DEFAULT_HEIGHT, "draw mouse demo");
    /* initialise turtle */
    turtle_init(window, -320, -180, 320, 180);

    uint32_t tps = 60; // ticks per second (locked to fps in this case)
    uint64_t tick = 0; // count number of ticks since application started
    clock_t start, end;

    turtle_pen_color(0, 0, 0); // set color to black
    turtle_pen_size(10); // set size to 10

    while (turtle.close == 0) {
        start = clock();
        turtle_get_mouse_coordinates();
        turtle_goto(turtle.mouseX, turtle.mouseY);
        if (turtle_mouse_down()) {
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
}
```

## Moving circle with arrow keys:

```C
#define TURTLE_IMPLEMENTATION // exclude this line if compiling with -lturtle
#include "turtle.h"
#include <time.h>

int main(int argc, char *argv[]) {
    /* Initialise window */
    GLFWwindow *window = turtle_create_window(TURTLE_WINDOW_DEFAULT_WIDTH, TURTLE_WINDOW_DEFAULT_HEIGHT, "controls demo");
    /* initialise turtle */
    turtle_init(window, -320, -180, 320, 180);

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
}
```

# Turtle Text Examples

## Draw Mouse Coordinates

```C
#define TURTLE_IMPLEMENTATION // exclude this line if compiling with -lturtle
#include "turtle.h"
#include <time.h>

int main(int argc, char *argv[]) {
    /* Initialise window */
    GLFWwindow *window = turtle_create_window(TURTLE_WINDOW_DEFAULT_WIDTH, TURTLE_WINDOW_DEFAULT_HEIGHT, "draw mouse demo");
    /* initialise turtle */
    turtle_init(window, -320, -180, 320, 180);
    /* initialise turtle_text */
    turtle_text_init("config/roberto.tgl");

    uint32_t tps = 60; // ticks per second (locked to fps in this case)
    uint64_t tick = 0; // count number of ticks since application started
    clock_t start, end;

    turtle_pen_color(0, 0, 0);
    turtle_pen_size(0.5);

    while (turtle.close == 0) {
        start = clock();
        turtle_clear(); // clear the screen
        turtle_get_mouse_coordinates();
        turtle_goto(turtle.mouseX - 3, turtle.mouseY);
        turtle_pen_down();
        turtle_goto(turtle.mouseX + 3, turtle.mouseY);
        turtle_pen_up();
        turtle_goto(turtle.mouseX, turtle.mouseY - 3);
        turtle_pen_down();
        turtle_goto(turtle.mouseX, turtle.mouseY + 3);
        turtle_pen_up();
        turtle_text_write_stringf(turtle.mouseX + 2, turtle.mouseY + 6, 5, 0, "%.2lf, %.2lf", turtle.mouseX, turtle.mouseY);
        turtle_update(); // update the screen
        end = clock();
        while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
            end = clock();
        }
        tick++;
    }
    turtle_free();
}
```

## Dialog Box

```C
#define TURTLE_IMPLEMENTATION // exclude this line if compiling with -lturtle
#include "turtle.h"
#include <time.h>

int main(int argc, char *argv[]) {
    /* Initialise window */
    GLFWwindow *window = turtle_create_window(TURTLE_WINDOW_DEFAULT_WIDTH, TURTLE_WINDOW_DEFAULT_HEIGHT, "dialog demo");
    /* initialise turtle */
    turtle_init(window, -320, -180, 320, 180);
    /* initialise turtle_text */
    turtle_text_init("config/roberto.tgl");

    uint32_t tps = 60; // ticks per second (locked to fps in this case)
    uint64_t tick = 0; // count number of ticks since application started
    clock_t start, end;
    char dialog[][128] = {
        "Hey it's nice to meet you",
        "This world is imperfect.",
        "What",
        "If only I could wipe away the impurities,",
        "Is anybody else listening to this",
        "and make it as beautiful as me!",
        "14 hours of gameplay later",
        "Lysanderoth! You were behind all this?",
        "Yes it was I. My machinations lay undetected for years\nfor I am a master of deception",
    };
    uint8_t color[][3] = {
        140, 140, 255,
        255, 80, 80,
        140, 140, 255,
        255, 80, 80,
        140, 140, 255,
        255, 80, 80,
        160, 160, 160,
        255, 40, 140,
        255, 80, 80,
    };
    int32_t dialogLength = sizeof(dialog) / 128;
    int32_t dialogIndex = 0;
    int32_t mouseFlag = 0;
    char text[8][128];

    while (turtle.close == 0) {
        start = clock();
        turtle_clear(); // clear the screen
        turtle_pen_color(60, 60, 60);
        turtle_rectangle(-320, -110, 320, -180);
        turtle_pen_color(color[dialogIndex][0], color[dialogIndex][1], color[dialogIndex][2]);
        int32_t lines = 0;
        int32_t next = 0;
        for (int32_t i = 0; i < strlen(dialog[dialogIndex]); i++) {
            text[lines][next] = dialog[dialogIndex][i];
            if (dialog[dialogIndex][i] == '\n') {
                text[lines][next] = '\0';
                lines++;
                next = -1;
            }
            next++;
        }
        text[lines][next] = '\0';
        lines++;
        for (int32_t i = 0; i < lines; i++) {
            turtle_text_write_unicode(text[i], -305, -130 - i * 20, 12, 0);
        }
        if (turtle_mouse_down()) {
            if (mouseFlag == 0) {
                dialogIndex++;
                mouseFlag = 1;
                if (dialogIndex >= dialogLength) {
                    dialogIndex = 0;
                }
            }
        } else {
            mouseFlag = 0;
        }
        turtle_update(); // update the screen
        end = clock();
        while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
            end = clock();
        }
        tick++;
    }
    turtle_free();
}
```

# Turtle Tools Examples

## Image Editor

```C
#define TURTLE_IMPLEMENTATION // exclude this line if compiling with -lturtle
#include "turtle.h"
#include <time.h>

enum {
    EDITOR_KEYS_LMB = 0,
    EDITOR_KEYS_RMB = 1,
    EDITOR_KEYS_LEFT_SHIFT = 2,
};

enum {
    DRAW_INDEX_RED = 0,
    DRAW_INDEX_GREEN = 1,
    DRAW_INDEX_BLUE = 2,
    DRAW_INDEX_ALPHA = 3,
    DRAW_INDEX_SIZE = 4,
    DRAW_INDEX_X = 5,
    DRAW_INDEX_Y = 6,
    DRAW_INDEX_PEN_DOWN = 7,
    DRAW_INDEX_NUMBER_OF_FIELDS = 8,
};

typedef struct {
    list_t *draw; // see DRAW_INDEX_X
    double sidebarX;
    double canvasX;
    double canvasY;
    double canvasWidth;
    double canvasHeight;
    double editingX;
    double editingY;
    double editingZoom;
    double anchorMouseX;
    double anchorMouseY;
    double anchorEditingX;
    double anchorEditingY;
    int8_t editingMoving;
    int8_t drawing;
    turtle_texture_t transparentTexture;
    turtle_tools_button_t *cameraButton;
    int32_t cameraAnimation;
    turtle_tools_slider_t *redChannel;
    double redSave;
    turtle_tools_slider_t *greenChannel;
    double greenSave;
    turtle_tools_slider_t *blueChannel;
    double blueSave;
    turtle_tools_slider_t *sizeSlider;
    int8_t lockOffsets;
    int8_t keys[8];
} image_editor_t;

image_editor_t self;

void init() {
    self.draw = list_init();
    self.sidebarX = 200;
    self.canvasX = -100;
    self.canvasY = 0;
    self.canvasWidth = 320;
    self.canvasHeight = self.canvasWidth / 4.0 * 3;
    self.editingX = 0;
    self.editingY = 0;
    self.editingZoom = 1;
    self.editingMoving = 0;
    self.drawing = 0;
    turtle_tools_set_theme(TT_THEME_DARK);
    /* create transparent texture */
    int32_t textureWidth = 1024;
    int32_t textureHeight = 768;
    uint8_t tColor1[3] = {60, 60, 60};
    uint8_t tColor2[3] = {80, 80, 80};
    int32_t gridSize = 16;
    uint8_t *transparent = malloc(textureWidth * textureHeight * 3);
    for (int32_t i = 0; i < textureHeight; i++) {
        int32_t color = 0;
        if (i % (gridSize * 2) < gridSize) {
            color = 1;
        }
        int32_t grid = 0;
        for (int32_t j = 0; j < textureWidth; j++) {
            if (color) {
                memcpy(transparent + i * textureWidth * 3 + j * 3, tColor1, 3);
                grid++;
            } else {
                memcpy(transparent + i * textureWidth * 3 + j * 3, tColor2, 3);
                grid++;
            }
            if (grid == gridSize) {
                color = !color;
                grid = 0;
            }
        }
    }
    self.transparentTexture = turtle_texture_load_array(transparent, textureWidth, textureHeight, GL_RGB);
    free(transparent);
    /* set up sidebar UI */
    self.cameraButton = turtle_tools_button_init(" 📷 ", NULL, 300, -165, 10);
    self.cameraButton -> shape = TT_BUTTON_SHAPE_ROUNDED_RECTANGLE;
    self.redChannel = turtle_tools_slider_init("", NULL, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, self.sidebarX, 120, 10, 80, 0, 255, NULL, 0);
    self.redChannel -> value = 255;
    self.redChannel -> defaultValue = self.redChannel -> value;
    self.greenChannel = turtle_tools_slider_init("", NULL, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, self.sidebarX, 100, 10, 80, 0, 255, NULL, 0);
    self.greenChannel -> value = 255;
    self.greenChannel -> defaultValue = self.greenChannel -> value;
    self.blueChannel = turtle_tools_slider_init("", NULL, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, self.sidebarX, 80, 10, 80, 0, 255, NULL, 0);
    self.blueChannel -> value = 255;
    self.blueChannel -> defaultValue = self.blueChannel -> value;
    self.sizeSlider = turtle_tools_slider_init("", NULL, TT_SLIDER_TYPE_HORIZONTAL, TT_SLIDER_ALIGN_CENTER, self.sidebarX, 60, 10, 80, 1, 25, NULL, 0);
    self.sizeSlider -> value = 5;
    self.sizeSlider -> defaultValue = self.sizeSlider -> value;
}

void render() {
    /* canvas */
    // turtleTexture(self.transparentTexture, self.canvasX - self.canvasWidth / 2, self.canvasY + self.canvasHeight / 2, self.canvasX + self.canvasWidth / 2, self.canvasY - self.canvasHeight / 2, 0);
    turtle_texture(self.transparentTexture, (self.canvasX + self.editingX - self.canvasWidth / 2) * self.editingZoom, (self.canvasY + self.editingY + self.canvasHeight / 2) * self.editingZoom, (self.canvasX + self.editingX + self.canvasWidth / 2) * self.editingZoom, (self.canvasY + self.editingY - self.canvasHeight / 2) * self.editingZoom, 0);
    for (int32_t drawIndex = 0; drawIndex < self.draw -> length; drawIndex += DRAW_INDEX_NUMBER_OF_FIELDS) {
        if (self.draw -> data[drawIndex + DRAW_INDEX_PEN_DOWN].i == -1) {
            /* draw texture */
            turtle_texture(self.draw -> data[drawIndex + DRAW_INDEX_RED].i, self.draw -> data[drawIndex + DRAW_INDEX_ALPHA].d, self.draw -> data[drawIndex + DRAW_INDEX_SIZE].i, self.draw -> data[drawIndex + DRAW_INDEX_X].d, self.draw -> data[drawIndex + DRAW_INDEX_Y].d, 0);
        } else {
            /* draw annotations */
            if (self.draw -> data[drawIndex + DRAW_INDEX_PEN_DOWN].i == 0) {
                turtle_pen_up();
            }
            turtle_goto((self.draw -> data[drawIndex + DRAW_INDEX_X].d + self.editingX + self.canvasX) * self.editingZoom, (self.draw -> data[drawIndex + DRAW_INDEX_Y].d + self.editingY + self.canvasY) * self.editingZoom);
            turtle_pen_size(self.draw -> data[drawIndex + DRAW_INDEX_SIZE].i * self.editingZoom);
            turtle_pen_color_alpha(self.draw -> data[drawIndex + DRAW_INDEX_RED].i, self.draw -> data[drawIndex + DRAW_INDEX_GREEN].i, self.draw -> data[drawIndex + DRAW_INDEX_BLUE].i, self.draw -> data[drawIndex + DRAW_INDEX_ALPHA].i);
            if (self.draw -> data[drawIndex + DRAW_INDEX_PEN_DOWN].i) {
                turtle_pen_down();
            }
        }
    }
    turtle_pen_up();
    turtle_goto(turtle.mouseX, turtle.mouseY);
    turtle_pen_size(self.sizeSlider -> value * self.editingZoom);
    turtle_pen_color_alpha(self.redChannel -> value, self.greenChannel -> value, self.blueChannel -> value, 0);
    turtle_pen_down();
    turtle_pen_up();
    /* occlude */
    turtle_tools_set_color(TT_COLOR_BACKGROUND);
    turtle_rectangle(-320, -180, 320, self.canvasY - self.canvasHeight / 2);
    turtle_rectangle(-320, 180, 320, self.canvasY + self.canvasHeight / 2);
    turtle_rectangle(-320, 180, self.canvasX - self.canvasWidth / 2, -180);
    turtle_rectangle(320, 180, self.canvasX + self.canvasWidth / 2, -180);
    /* handle camera button */
    if (self.cameraButton -> value) {
        self.cameraButton -> value = 0;
        self.cameraAnimation = 1;
    }
    /* handle RGB slider sync */
    if (self.lockOffsets) {
        if (self.redChannel -> value != self.redSave) {
            double offset = self.redChannel -> value - self.redSave;
            if (self.greenSave + offset > 255) {
                offset = 255 - self.greenSave;
            }
            if (self.blueSave + offset > 255) {
                offset = 255 - self.blueSave;
            }
            if (self.greenSave + offset < 0) {
                offset = 0 - self.greenSave;
            }
            if (self.blueSave + offset < 0) {
                offset = 0 - self.blueSave;
            }
            self.redChannel -> value = self.redSave + offset;
            self.greenChannel -> value = self.greenSave + offset;
            self.blueChannel -> value = self.blueSave + offset;
            self.greenSave = self.greenChannel -> value;
            self.blueSave = self.blueChannel -> value;
            self.redSave = self.redChannel -> value;
        }
        if (self.greenChannel -> value != self.greenSave) {
            double offset = self.greenChannel -> value - self.greenSave;
            if (self.redSave + offset > 255) {
                offset = 255 - self.redSave;
            }
            if (self.blueSave + offset > 255) {
                offset = 255 - self.blueSave;
            }
            if (self.redSave + offset < 0) {
                offset = 0 - self.redSave;
            }
            if (self.blueSave + offset < 0) {
                offset = 0 - self.blueSave;
            }
            self.greenChannel -> value = self.greenSave + offset;
            self.redChannel -> value = self.redSave + offset;
            self.blueChannel -> value = self.blueSave + offset;
            self.redSave = self.redChannel -> value;
            self.blueSave = self.blueChannel -> value;
            self.greenSave = self.greenChannel -> value;
        }
        if (self.blueChannel -> value != self.blueSave) {
            double offset = self.blueChannel -> value - self.blueSave;
            if (self.greenSave + offset > 255) {
                offset = 255 - self.greenSave;
            }
            if (self.redSave + offset > 255) {
                offset = 255 - self.redSave;
            }
            if (self.greenSave + offset < 0) {
                offset = 0 - self.greenSave;
            }
            if (self.redSave + offset < 0) {
                offset = 0 - self.redSave;
            }
            self.blueChannel -> value = self.blueSave + offset;
            self.greenChannel -> value = self.greenSave + offset;
            self.redChannel -> value = self.redSave + offset;
            self.greenSave = self.greenChannel -> value;
            self.redSave = self.redChannel -> value;
            self.blueSave = self.blueChannel -> value;
        }
    }
    /* render annotations to sliders */
    turtle_tools_set_color(TT_COLOR_TEXT);
    turtle_text_write_string("Red", self.redChannel -> x - self.redChannel -> length / 2 - self.redChannel -> size, self.redChannel -> y, self.redChannel -> size - 1, 100);
    turtle_text_write_stringf(self.redChannel -> x + self.redChannel -> length / 2 + self.redChannel -> size, self.redChannel -> y, self.redChannel -> size - 1, 0, "%.0lf", round(self.redChannel -> value));
    turtle_text_write_string("Green", self.greenChannel -> x -self. greenChannel -> length / 2 - self.greenChannel -> size, self.greenChannel -> y, self.greenChannel -> size - 1, 100);
    turtle_text_write_stringf(self.greenChannel -> x + self.greenChannel -> length / 2 + self.greenChannel -> size, self.greenChannel -> y, self.greenChannel -> size - 1, 0, "%.0lf", round(self.greenChannel -> value));
    turtle_text_write_string("Blue", self.blueChannel -> x - self.blueChannel -> length / 2 - self.blueChannel -> size, self.blueChannel -> y, self.blueChannel -> size - 1, 100);
    turtle_text_write_stringf(self.blueChannel -> x + self.blueChannel -> length / 2 + self.blueChannel -> size, self.blueChannel -> y, self.blueChannel -> size - 1, 0, "%.0lf", round(self.blueChannel -> value));
    turtle_text_write_string("Size", self.sizeSlider -> x - self.sizeSlider -> length / 2 - self.sizeSlider -> size, self.sizeSlider -> y, self.sizeSlider -> size - 1, 100);
    turtle_text_write_stringf(self.sizeSlider -> x + self.sizeSlider -> length / 2 + self.sizeSlider -> size, self.sizeSlider -> y, self.sizeSlider -> size - 1, 0, "%.0lf", round(self.sizeSlider -> value));
    turtle_pen_color(self.redChannel -> value, self.greenChannel -> value, self.blueChannel -> value);
    turtle_pen_size(16);
    turtle_goto(self.sidebarX, 40);
    turtle_pen_down();
    turtle_pen_up();
}

void frame_bounds_check() {
    if ((self.canvasX + self.canvasWidth / 2 + self.editingX) * self.editingZoom < self.canvasX + self.canvasWidth / 2) {
        self.editingX = (self.canvasX + self.canvasWidth / 2) / self.editingZoom - self.canvasX - self.canvasWidth / 2;
    }
    if ((self.canvasX - self.canvasWidth / 2 + self.editingX) * self.editingZoom > self.canvasX - self.canvasWidth / 2) {
        self.editingX = (self.canvasX - self.canvasWidth / 2) / self.editingZoom - self.canvasX + self.canvasWidth / 2;
    }
    if ((self.canvasY + self.canvasHeight / 2 + self.editingY) * self.editingZoom < self.canvasY + self.canvasHeight / 2) {
        self.editingY = (self.canvasY + self.canvasHeight / 2) / self.editingZoom - self.canvasY - self.canvasHeight / 2;
    }
    if ((self.canvasY - self.canvasHeight / 2 + self.editingY) * self.editingZoom > self.canvasY - self.canvasHeight / 2) {
        self.editingY = (self.canvasY - self.canvasHeight / 2) / self.editingZoom - self.canvasY + self.canvasHeight / 2;
    }
}

void mouse() {
    if (turtle_key_pressed(GLFW_KEY_LEFT_SHIFT)) {
        self.keys[EDITOR_KEYS_LEFT_SHIFT] = 1;
        if (self.lockOffsets == 0) {
            self.lockOffsets = 1;
            self.redSave = self.redChannel -> value;
            self.greenSave = self.greenChannel -> value;
            self.blueSave = self.blueChannel -> value;
        }
    } else {
        self.lockOffsets = 0;
        self.keys[EDITOR_KEYS_LEFT_SHIFT] = 0;
    }
    if (turtle_mouse_left()) {
        if (self.keys[EDITOR_KEYS_LMB] == 0) {
            self.keys[EDITOR_KEYS_LMB] = 1;
            if (turtle.mouseX >= self.canvasX - self.canvasWidth / 2 && turtle.mouseX <= self.canvasX + self.canvasWidth / 2 && turtle.mouseY >= self.canvasY - self.canvasHeight / 2 && turtle.mouseY <= self.canvasY + self.canvasHeight / 2) {
                list_append(self.draw, (unitype) (uint8_t) self.redChannel -> value, 'i'); // DRAW_INDEX_RED
                list_append(self.draw, (unitype) (uint8_t) self.greenChannel -> value, 'i'); // DRAW_INDEX_GREEN
                list_append(self.draw, (unitype) (uint8_t) self.blueChannel -> value, 'i'); // DRAW_INDEX_BLUE
                list_append(self.draw, (unitype) 0, 'i'); // DRAW_INDEX_ALPHA
                list_append(self.draw, (unitype) self.sizeSlider -> value, 'i'); // DRAW_INDEX_SIZE
                list_append(self.draw, (unitype) (turtle.mouseX / self.editingZoom - self.editingX - self.canvasX), 'd'); // DRAW_INDEX_X
                list_append(self.draw, (unitype) (turtle.mouseY / self.editingZoom - self.editingY - self.canvasY), 'd'); // DRAW_INDEX_Y
                list_append(self.draw, (unitype) 0, 'i'); // DRAW_INDEX_PEN_DOWN
                self.drawing = 1;
            }
        }
        if (self.drawing) {
            list_append(self.draw, (unitype) (uint8_t) self.redChannel -> value, 'i'); // DRAW_INDEX_RED
            list_append(self.draw, (unitype) (uint8_t) self.greenChannel -> value, 'i'); // DRAW_INDEX_GREEN
            list_append(self.draw, (unitype) (uint8_t) self.blueChannel -> value, 'i'); // DRAW_INDEX_BLUE
            list_append(self.draw, (unitype) 0, 'i'); // DRAW_INDEX_ALPHA
            list_append(self.draw, (unitype) self.sizeSlider -> value, 'i'); // DRAW_INDEX_SIZE
            list_append(self.draw, (unitype) (turtle.mouseX / self.editingZoom - self.editingX - self.canvasX), 'd'); // DRAW_INDEX_X
            list_append(self.draw, (unitype) (turtle.mouseY / self.editingZoom - self.editingY - self.canvasY), 'd'); // DRAW_INDEX_Y
            list_append(self.draw, (unitype) 1, 'i'); // DRAW_INDEX_PEN_DOWN
        }
    } else {
        self.keys[EDITOR_KEYS_LMB] = 0;
        self.drawing = 0;
    }
    if (turtle_mouse_right()) {
        if (self.keys[EDITOR_KEYS_RMB] == 0) {
            self.keys[EDITOR_KEYS_RMB] = 1;
            if (turtle.mouseX >= self.canvasX - self.canvasWidth / 2 && turtle.mouseX <= self.canvasX + self.canvasWidth / 2 && turtle.mouseY >= self.canvasY - self.canvasHeight / 2 && turtle.mouseY <= self.canvasY + self.canvasHeight / 2) {
                self.anchorEditingX = self.editingX;
                self.anchorEditingY = self.editingY;
                self.anchorMouseX = turtle.mouseX;
                self.anchorMouseY = turtle.mouseY;
                self.editingMoving = 1;
            }
        } else {
            if (self.editingMoving) {
                self.editingX = self.anchorEditingX + (turtle.mouseX - self.anchorMouseX) / self.editingZoom;
                self.editingY = self.anchorEditingY + (turtle.mouseY - self.anchorMouseY) / self.editingZoom;
                frame_bounds_check();
            }
        }
    } else {
        self.keys[EDITOR_KEYS_RMB] = 0;
    }
    /* scrollwheel */
    double scroll = turtle_mouse_wheel();
    if (scroll > 0) {
        if (turtle.mouseX >= self.canvasX - self.canvasWidth / 2 && turtle.mouseX <= self.canvasX + self.canvasWidth / 2 && turtle.mouseY >= self.canvasY - self.canvasHeight / 2 && turtle.mouseY <= self.canvasY + self.canvasHeight / 2) {
            /* zoom in (frame) */
            const double scrollSpeed = 1.1;
            self.editingX -= (turtle.mouseX * (-1 / scrollSpeed + 1)) / self.editingZoom;
            self.editingY -= (turtle.mouseY * (-1 / scrollSpeed + 1)) / self.editingZoom;
            self.editingZoom *= scrollSpeed;
            frame_bounds_check();
        }
    } else if (scroll < 0) {
        if (turtle.mouseX >= self.canvasX - self.canvasWidth / 2 && turtle.mouseX <= self.canvasX + self.canvasWidth / 2 && turtle.mouseY >= self.canvasY - self.canvasHeight / 2 && turtle.mouseY <= self.canvasY + self.canvasHeight / 2) {
            /* zoom out (frame) */
            const double scrollSpeed = 1.1;
            self.editingZoom /= scrollSpeed;
            if (self.editingZoom < 1) {
                self.editingZoom = 1;
            }
            self.editingX += (turtle.mouseX * (-1 / scrollSpeed + 1)) / self.editingZoom;
            self.editingY += (turtle.mouseY * (-1 / scrollSpeed + 1)) / self.editingZoom;
            frame_bounds_check();
        }
    }
}

int32_t load_image(char *filename) {
    turtle_texture_t texture = turtle_texture_load(filename);
    if (texture == -1) {
        return -1;
    }
    turtle_texture_print(texture);
    int32_t width = turtle_texture_get_width(texture);
    int32_t height = turtle_texture_get_height(texture);
    double aspect = (double) width / height;
    /* fit to screen */
    double clampHeight;
    if (aspect > self.canvasX / self.canvasY) {
        clampHeight = self.canvasWidth / aspect / 2;
    } else {
        clampHeight = self.canvasHeight / 2;
    }
    list_append(self.draw, (unitype) texture, 'i'); // DRAW_INDEX_RED (special - texture handle)
    list_append(self.draw, (unitype) width, 'i'); // DRAW_INDEX_GREEN (special - width)
    list_append(self.draw, (unitype) height, 'i'); // DRAW_INDEX_BLUE (special - height)
    list_append(self.draw, (unitype) (self.canvasX - clampHeight * aspect), 'd'); // DRAW_INDEX_ALPHA (special - x1)
    list_append(self.draw, (unitype) (self.canvasY - clampHeight), 'd'); // DRAW_INDEX_SIZE (special - y1)
    list_append(self.draw, (unitype) (self.canvasX + clampHeight * aspect), 'd'); // DRAW_INDEX_X (special - x2)
    list_append(self.draw, (unitype) (self.canvasY + clampHeight), 'd'); // DRAW_INDEX_Y (special - y2)
    list_append(self.draw, (unitype) -1, 'i'); // DRAW_INDEX_PEN_DOWN (special - signifier)
    return 0;
}

void parse_ribbon_output() {
    if (turtleToolsRibbon.output[0] == 0) {
        return;
    }
    turtleToolsRibbon.output[0] = 0;
    if (turtleToolsRibbon.output[1] == 0) { // File
        if (turtleToolsRibbon.output[2] == 1) { // New
            list_clear(osToolsFileDialog.selectedFilenames);
            for (int32_t drawIndex = 0; drawIndex < self.draw -> length; drawIndex += DRAW_INDEX_NUMBER_OF_FIELDS) {
                if (self.draw -> data[drawIndex + DRAW_INDEX_PEN_DOWN].i == -1) {
                    /* unload texture */
                    turtle_texture_unload(self.draw -> data[drawIndex + DRAW_INDEX_RED].i);
                }
            }
            list_clear(self.draw);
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
            if (os_tools_file_dialog_open(OSTOOLS_FILE_DIALOG_SINGLE_SELECT, OSTOOLS_FILE_DIALOG_FILE, "", NULL) != -1) {
                if (load_image(osToolsFileDialog.selectedFilenames -> data[0].s)) {
                    printf("Failed to load image %s\n", osToolsFileDialog.selectedFilenames -> data[0].s);
                }
            }
        }
    }
    if (turtleToolsRibbon.output[1] == 1) { // View
        if (turtleToolsRibbon.output[2] == 1) { // Change theme
            if (turtleToolsTheme == TT_THEME_DARK) {
                turtle_background_color(36, 30, 32);
                turtle_tools_set_theme(TT_THEME_COLT);
                printf("Theme: Colt\n");
            } else if (turtleToolsTheme == TT_THEME_COLT) {
                turtle_background_color(212, 201, 190);
                turtle_tools_set_theme(TT_THEME_NAVY);
                printf("Theme: Navy\n");
            } else if (turtleToolsTheme == TT_THEME_NAVY) {
                turtle_background_color(255, 255, 255);
                turtle_tools_set_theme(TT_THEME_LIGHT);
                printf("Theme: Light\n");
            } else if (turtleToolsTheme == TT_THEME_LIGHT) {
                turtle_background_color(30, 30, 30);
                turtle_tools_set_theme(TT_THEME_DARK);
                printf("Theme: Dark\n");
            }
        } 
    }
}

int main(int argc, char *argv[]) {
    /* Initialise window */
    GLFWwindow *window = turtle_create_window(TURTLE_WINDOW_DEFAULT_WIDTH, TURTLE_WINDOW_DEFAULT_HEIGHT, "image editor demo");
    /* initialise turtle */
    turtle_init(window, -320, -180, 320, 180);
    /* initialise turtle_text */
    turtle_text_init("config/roberto.tgl");
    /* initialise ribbon */
    list_t *ribbonConfig = list_init();
    list_append(ribbonConfig, (unitype) "File, 📄 New, 📄 Save, 📄 Save As..., 📄 Open", 's');
    list_append(ribbonConfig, (unitype) "View, Change Theme", 's');
    turtle_tools_ribbon_init_list(ribbonConfig);
    /* initialise os_tools */
    os_tools_init(argv[0], window);

    init();

    uint32_t tps = 60; // ticks per second (locked to fps in this case)
    uint64_t tick = 0; // count number of ticks since application started
    clock_t start, end;

    while (turtle.close == 0) {
        start = clock();
        turtle_clear(); // clear the screen
        turtle_get_mouse_coordinates();
        mouse();
        render();
        parse_ribbon_output(); // user defined function to use ribbon
        turtle_tools_update(); // update turtleTools
        /* render camera flash (in front of all UI) */
        if (self.cameraAnimation > 0) {
            turtle_rectangle_color(-320, -180, 320, 180, 255, 255, 255, self.cameraAnimation * 10);
            self.cameraAnimation++;
            if (self.cameraAnimation > 25) {
                self.cameraAnimation = 0;
            }
        }
        turtle_update(); // update the screen
        end = clock();
        while ((double) (end - start) / CLOCKS_PER_SEC < (1.0 / tps)) {
            end = clock();
        }
        tick++;
    }
    turtle_free();
}
```

# Os Tools Examples