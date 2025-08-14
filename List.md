The list module or unitype list is a resizable array that can hold a variety of different types. It accomplishes this by using a union called `unitype` defined in [list.h](https://github.com/Known4225/turtle/blob/development/include/list.h):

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

A list is of type `list_t *` and is created with `list_init()`
```C
list_t *newList = list_init(); // create a new list
```

To add items to the list, use `list_append()`. You'll need to cast your item to a unitype as well as provide the type
```C
list_append(newList, (unitype) 0, 'i'); // adds 0 to the list as an integer
```
Rather than remember which characters correspond to which types (some of which are very unintuitive), you can use elements from the `list_type_t` enum defined in [list.h](https://github.com/Known4225/turtle/blob/development/include/list.h):
```C
typedef enum {
    LIST_TYPE_BOOL = 'b',
    LIST_TYPE_CHAR = 'c',
    LIST_TYPE_INT8 = 'e',
    LIST_TYPE_UINT8 = 'b',
    LIST_TYPE_INT16 = 'j',
    LIST_TYPE_UINT16 = 'h',
    LIST_TYPE_INT32 = 'i',
    LIST_TYPE_UINT32 = 'u',
    LIST_TYPE_INT64 = 'm',
    LIST_TYPE_UINT64 = 'l',
    LIST_TYPE_FLOAT = 'f',
    LIST_TYPE_DOUBLE = 'd',
    LIST_TYPE_STRING = 's',
    LIST_TYPE_POINTER = 'p',
    LIST_TYPE_LIST = 'r',
} list_type_t;
```

I rec
