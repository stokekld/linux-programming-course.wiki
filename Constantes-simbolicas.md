
* Evitar *magic numbers* o variables hardcode
* la definición se reemplazará por el texto

```c
#define UPPER 100
```

# external variables

```c
int max;

main() {
    ...
}
```

* La declaración de *extern* es necesaria en los demas archivos donde
  se use la variable global definida en el primer archivo

```c
extern int max;
```

# Bitwise Operators

* & bitwise AND
* | bitwise inclusive OR
* ^ bitwise exclusive OR
* << left shift
* >> right shift
* ~ complemento a uno

hostid.c

# Goto and labels

# Header Flies

# Static variables

* La declaración static implica que la función o variable externa, está limitada por el scope del archivo fuente en
  el que está compilado
* las declaraciones no tendrán conflicto si hay otras declaraciones igual en otros archivos

# The C Preprocessor

* Inlcusion de archivos
```c
#include "filename"
#include <filename>
```

* Macros
```
#define forever for (;;)
#define max(A, B) ((A) > (B) ? (A) : (B))
#undef getchar  // Se puede quitar la definición para asegurarte que es una función y no una macro
```

* Inclusión condicional
```c
#ifndef HDR

#define HDR

#endif
```

```c
#if SYSTEM == SYSV
    ...
#endif
```
