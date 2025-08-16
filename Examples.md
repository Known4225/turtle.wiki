- [List examples](#list-examples)
- [Turtle examples](#turtle-examples)
- [TurtleText examples](#turtletext-examples)
- [TurtleTools examples](#turtletools-examples)
- [OsTools examples](#ostools-examples)

# List Examples

Generating prime numbers:
```C
#define UNITYPE_LIST_IMPLEMENTATION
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


# TurtleText Examples

# TurtleTools Examples

# OsTools Examples