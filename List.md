The list module or unitype list is a resizable array that can hold a variety of different types. It accomplishes this by using a union called `unitype` defined in [list.h](https://github.com/Known4225/turtle/blob/development/include/list.h)

```C
typedef union {
    signed char ch;
    bool bo;
    int8_t c;
    uint8_t b;
    int16_t h;
    uint16_t hu;
    int32_t i;
    uint32_t u;
    int64_t li;
    uint64_t l;
    float f;
    double d; // i will stand by it. d should be double
    double lf;
    char *s;
    void *p;
    list_t *r;
    list_t *list;
} unitype;
```

