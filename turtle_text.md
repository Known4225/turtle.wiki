[turtle_text](https://github.com/Known4225/turtle/blob/development/include/turtle_text.h) is an extension to turtle that adds a simple way to write text to the screen. It turns out that text rendering in graphics can get [quite complicated](https://learnopengl.com/In-Practice/Text-Rendering) but keep in mind that turtle_text comes with many limitations including:
- Simplified font format incompatible with standard font file formats
- Only 430 characters currently supported across the latin, cyrillic, and greek alphabets as well as numbers and some symbols (not a hard limit, but a limit of how many characters that I have personally created)
- No support for variable stroke-width within a character, this makes creating a font like Times New Roman impossible
- Font builder tool still in development ([legacy tool](https://turbowarp.org/765971484/fullscreen?hqpen) is built in scratch)
- The C language isn't super good at [handling unicode](https://www.cprogramming.com/tutorial/unicode.html) in general

That said, for simple applications and tools, this library has proved sufficient.

To initialise turtle_text you have to first initialse [turtle](https://github.com/Known4225/turtle/wiki/Turtle). Once that's done you can initialise turtle_text with `turtle_text_init()`:

```C
/* initialise turtle_text */
turtle_text_init("config/roberto.tgl");
```

We'll need to supply this function a path to a `.tgl` font file. Now this isn't a file type that you'll ever see in the wild. This is a font file with a special format used only by this library (it's called tgl for textGL, the old name for this library). I have created two fonts which are located in the [config folder](https://github.com/Known4225/turtle/tree/main/config) of the repository. These fonts are `roberto.tgl`, a font based on google's [roboto](https://fonts.google.com/specimen/Roboto), and `robertoMono.tgl` which is based on [roboto mono](https://fonts.google.com/specimen/Roboto+Mono).

You can also initialise turtle_text with `NULL`, which will load turtle_text's internal copy of `roberto.tgl`. This means that binaries created with turtle are portable and don't depend on this font file being present to render text (if you use any font other than `roberto.tgl`, then you'll need that file to exist at runtime otherwise the font will revert to roberto).

There are two main functions of turtle_text. `turtle_text_write_string` and `turtle_text_get_string_length`

# Writing Text

Lets write to the screen:
```C
turtle_text_write_string("Hello World", 0, 0, 20, 50); // write "Hello World" to the center of the screen with a size of 20
```

<img width="418" height="71" alt="image" src="https://github.com/user-attachments/assets/2b5150a6-0386-4951-90ff-532cb4af2fd7" />

The arguments of this function are the 
- string, a null terminated C string
- X, coordinate
- Y, coordinate
- size, height of text in coordinates
- align, a value ranging from 0 to 100, with 0 being left justified, 50 being center justified, and 100 being right justified

Lets analyse exactly where the text is written to, I'll draw a dot at `(0, 0)`:
```C
turtle_pen_color(0, 0, 0);
turtle_text_write_string("Hello World", 0, 0, 20, 50); // write "Hello World" to the center of the screen with a size of 20
turtle_goto(0, 0);
turtle_pen_size(3);
turtle_pen_color(255, 0, 0);
turtle_pen_down();
turtle_pen_up();
turtle_main_loop();
```

<img width="420" height="77" alt="image" src="https://github.com/user-attachments/assets/f37bfd0b-3d13-49b1-9e32-ebdd40ef50e1" />

Note that the height that the text is drawn at is centered at the specified height. This is true for any alignment:
```C
turtle_pen_color(0, 0, 0);
turtle_text_write_string("Hello World", 0, 0, 20, 0);
turtle_goto(0, 0);
turtle_pen_size(3);
turtle_pen_color(255, 0, 0);
turtle_pen_down();
turtle_pen_up();
turtle_main_loop();
```

<img width="418" height="70" alt="image" src="https://github.com/user-attachments/assets/40cb22ab-5ca8-4bb1-815c-cc10798007e5" />

The other core feature of turtle_text is getting the length, in coordinates, of the a string of text. All you need for this function is the string and the size.

```C
double renderLength = turtle_text_get_string_length("Hello World", 20);
printf("%lf\n", renderLength);
```

This is useful for sizing elements dynamically as text changes
```C
turtle_pen_color(0, 0, 0);
turtle_text_write_string("Hello World", 0, 0, 20, 50);
double renderLength = turtle_text_get_string_length("Hello World", 20);
turtle_goto(-renderLength / 2 - 2, -11);
turtle_pen_size(1);
turtle_pen_color(255, 0, 0);
turtle_pen_down();
turtle_goto(renderLength / 2 + 2, -11);
turtle_goto(renderLength / 2 + 2, 11);
turtle_goto(-renderLength / 2 - 2, 11);
turtle_goto(-renderLength / 2 - 2, -11);
turtle_pen_up();
turtle_main_loop();
```

<img width="435" height="86" alt="image" src="https://github.com/user-attachments/assets/fe229b40-0c33-4222-9b52-d6037d37dc2b" />

# Variants

A unicode variant of writing text called `turtleTextWriteUnicode()` exists to allow non-ASCII characters to be written.
```C
turtle_text_write_unicode(u8"çöp", 0, 0, 20, 50);
```

<img width="133" height="86" alt="image" src="https://github.com/user-attachments/assets/eb8cdd3d-c6c3-4b0b-b0df-f06984f9c318" />

There is also a formatted variant of both the turtleTextWriteString and turtleTextWriteUnicode functions which works like printf. The string argument has moved to the back of the function so keep that in mind.

```C
int32_t iter = 10;
turtle_text_write_stringf(0, 0, 20, 50, "iter %d", iter);
```

<img width="242" height="73" alt="image" src="https://github.com/user-attachments/assets/00acbc3d-10ed-470c-a34b-0d135731afe5" />

And there's a unicode version
```C
int32_t microseconds = 1500;
turtle_text_write_unicodef(0, 0, 20, 50, u8"%dμs", microseconds);
```

<img width="248" height="88" alt="image" src="https://github.com/user-attachments/assets/9ef14218-21cc-4e0a-b549-2e2b44d34fa5" />

All of these versions also have a separate function that allows rotation:

```C
/* Write a string to the screen (with rotation) */
void turtle_text_write_string_rotated(const char *str, double x, double y, double size, double align, double rotate);

/* Write a formatted string to the screen (with rotation) */
void turtle_text_write_stringf_rotated(double x, double y, double size, double align, double rotate, const char *str, ...);

/* Write a utf8-string to the screen (with rotation) */
void turtle_text_write_unicode_rotated(const char *str, double x, double y, double size, double align, double rotate);

/* Write a formatted utf8-string to the screen (with rotation) */
void turtle_text_write_unicodef_rotated(double x, double y, double size, double align, double rotate, const char *str, ...);
```

Note that this rotation is a bearing angle in degrees, with `0` being not rotated, `90` being rotated clockwise by 90 degrees, and etc.

If you simply want all the features all the time, feel free to use the `turtle_text_write_unicodef_rotated()` function exclusively. The limited options provide minor performance benefits for applications that don't need rotation, unicode, or special formatting.

# All Functions

Write a string to the screen
```C
void turtle_text_write_string(const char *str, double x, double y, double size, double align);
```

Write a formatted string to the screen (max of 2048 characters)
```C
void turtle_text_write_stringf(double x, double y, double size, double align, const char *str, ...);
```

Write a string to the screen (with rotation)
```C
void turtle_text_write_string_rotated(const char *str, double x, double y, double size, double align, double rotate);
```

Write a formatted string to the screen (with rotation) (max of 2048 characters)
```C
void turtle_text_write_stringf_rotated(double x, double y, double size, double align, double rotate, const char *str, ...);
```

Write a utf8-string to the screen
```C
void turtle_text_write_unicode(const char *str, double x, double y, double size, double align);
```

Write a formatted utf8-string to the screen (max of 2048 characters)
```C
void turtle_text_write_unicodef(double x, double y, double size, double align, const char *str, ...);
```

Write a utf8-string to the screen (with rotation)
```C
void turtle_text_write_unicode_rotated(const char *str, double x, double y, double size, double align, double rotate);
```

Write a formatted utf8-string to the screen (with rotation) (max of 2048 characters)
```C
void turtle_text_write_unicodef_rotated(double x, double y, double size, double align, double rotate, const char *str, ...);
```

Gets the length of a formatted string in coordinates on the screen
```C
double turtle_text_get_string_length(const char *str, double size);
```

Gets the length of a string in coordinates on the screen (max of 2048 characters)
```C
double turtle_text_get_string_lengthf(double size, const char *str, ...);
```

Gets the length of a formatted utf8-string in coordinates on the screen
```C
double turtle_text_get_unicode_length(const char *str, double size);
```

Gets the length of a utf8-string in coordinates on the screen (max of 2048 characters)
```C
double turtle_text_get_unicode_lengthf(double size, const char *str, ...);
```

Cut the text of a string such that it will fit in a coordinate size width (0 - left truncate, 1 - right truncate)
```C
void turtle_text_truncate_string(char *str, double size, double width, int8_t leftRight);
```