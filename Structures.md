
```c
struct point {
    int x;
    int y;
};

struct point pt;
struct point maxpt = { 320, 200 };

printf("%d,%d", pt.x, pt.y);
```

* Se puede considerar como cualquier variable:
    * Se puede mandar o recibir desde una función

* Structure pointers: Lo mismo que una variable normal
```c
struct point origin, *pp;
pp = &origin;
printf("%d\n", (*pp).x);
printf("%d\n", pp->x);
```

* Array of structures
* Self-referential structures (tree, linked list)
* Typedef
* Unions
