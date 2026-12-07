# printf

**A from-scratch implementation of the C `printf` function (`_printf`), built for the ALX Software Engineering programme project "0x11. C - printf".**

## What it does

`_printf(const char *format, ...)` writes formatted output to standard output using only `write`, `malloc`, `free` and the `stdarg` macros, and returns the number of characters printed (or `-1` if `format` is `NULL`).

Conversion specifiers implemented in the code:

| Specifier | Prints |
| --- | --- |
| `%c` | a character |
| `%s` | a string |
| `%d`, `%i` | a signed integer |
| `%x`, `%X` | an unsigned integer in lowercase / uppercase hexadecimal |
| `%o` | an unsigned integer in octal |
| `%%` | a literal percent sign |

Any other `%` sequence is printed as is. The later tasks of the project (custom specifiers, flags, length modifiers, field width, precision, local buffer) are not implemented here.

## Files

| File | Description |
| --- | --- |
| `_printf.c` | The main `_printf` function: walks the format string and dispatches on each `%` |
| `driver.c` | Selects the print function that matches a conversion specifier |
| `printc.c`, `printstr.c`, `printint.c`, `printhex.c`, `printocta.c`, `printpercent.c` | One printer per conversion specifier |
| `_putchar.c`, `_puts.c` | Output helpers built on `write` |
| `holberton.h` | Header with all prototypes |
| `man_3_printf` | Man page for `_printf` |

## Compile and use

The project is compiled with:

```sh
gcc -Wall -Werror -Wextra -pedantic *.c
```

Only the library sources live in the repository root, so put your own test `main.c` (which includes `holberton.h`) next to them, or compile it explicitly:

```sh
gcc -Wall -Werror -Wextra -pedantic -Wno-format _printf.c driver.c _putchar.c _puts.c \
    printc.c printstr.c printint.c printhex.c printocta.c printpercent.c main.c -o test
./test
```

Example `main.c`:

```c
#include "holberton.h"

int main(void)
{
	_printf("Hello %s, %d in hex is %x\n", "world", 255, 255);
	return (0);
}
```

To read the man page: `man ./man_3_printf`.

## Authors

Bereket Zelalem, Cristhiam Camilo Baquero Gomez and Camilo Bayona Orduz.
