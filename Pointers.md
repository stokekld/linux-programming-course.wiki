## Introducción

* Un apuntador es una variable que contiene la dirección de una variable
* Es fácil crear programas imposibles de entender si no tenemos mucho cuidado, estos pueden apuntar aun valor inesperado.

<!-- Checar la parte de goto, lo mencionan en el libro -->

* **void \***: 
* Un apuntador es un grupo de celdas (2 o 4) que pueden almacenar una dirección
* El operador unario **&**, nos da la dirección de un objeto. En este ejemplo se asigna la dirección de c en la variable p. Este operador solo aplica en objetos en memoria: variables y arreglos.
    ```C
    p = &c;
    ```
* El operador unario ***** es de indirección (indirection) o desreferenciación (dereferencing)
* Cuando este es aplicado a un apuntador, se tiene acceso al objeto al que apunta.
    ```C
    int x = 1, y = 2, z[10];
    int *ip;    // apuntador a entero (declaración)

    ip = &x;    // apuntador ip a punta a x
    y = *ip;    // y cambia su valor a 1
    *ip = 0;    // x ahora vale 0
    ip = &z[0]; // ip ahora apunta a z[0]
    ```
* El apuntador void is usado para contener cualquier tipo de apuntador pero no se puede desreferenciar por si solo.
* Todas la operaciones son válidas. %% Checa la última línea, hay que correr hacer un programa para estar seguro %%
    ```c
    *ip = *ip + 10    // lo que sea a donde apunte ip, lo incrementa en 10
    y = *ip + 1       // lo que sea a donde apunte ip, se aumenta 1 y se le asigne a y
    *ip += 1          // lo que sea a donde apunte ip, se incrementa en 1
    ++*ip
    (*ip)++
    *ip++             // incrementa la dirección de ip y nos da el valor
    ip = iq           // Siendo una variable, un apuntador se puede asignar a otro
    ```

## Argumentos a funciones

### Paso por referencia

* Se accesan indirectamente

	```c
	void swap(int *px, int *py) {
		int temp;
		temp = *px;
		*px = *py;
		*py = temp;
	}
	
	swap(&a, &b);
	```

%% Se hace referencia a getint y scanf, checar funciones %%

## Arreglos

*  En el siguiente ejemplo `pa` ahora apunta al elemento 0 del arreglo a
```c
int a[10];
int *pa;
pa = &a[0];    // o puede ser escrito pa = a
```

* Si `pa` apunta a algún elemento en particular entonces , por definición `pa + 1` apunta al siguiente elemento.
* Entonces, `pa + i` apunta al i-esimo elemento después de `pa` y `pa - i` al i-esimo elemento antes.
* El nombre de un arreglo puede ser un sinónimo para su elemento inicial, `pa = a`
* Dado lo anterior la expresión `a[i]`, también se puede escribir de la siguiente manera `*(a + i)`
* Para obtener la dirección de algún elemento, anteriormente lo hacíamos así `&a[i]`, pero también podemos referirnos de esta manera `a + i`
* En el caso contrario si pa es un apuntador a algún elemento, `pa[i]` es una equivalencia a `*(pa + i)`
* Pero las cualidades de los apuntadores no las tiene el nombre de un arreglo, todas sus funcionalidades anteriores son ilegales.
* Para describir un apuntador en los argumentos de una función se puede hacer de la siguiente manera `int strlen(char s[])` y `int strlen(char *s)` teniendo preferencia en el último
* Es posible pasar una parte de algún arreglo, pasando la dirección  del comienzo del subarreglo. `f(&a[2])` o `f(a + 2)`

## Strings

* Diferencia entre arreglo y apuntador
    * Arreglo: Es suficientemente grande para contener la cadena y termina con '\0'.
      Los caracteres individuales dentro del arreglo pueden ser cambiados pero el nombre del arreglo
      siempre apuntará a la misma localidad.
    * Apuntador: En cambio este apunta a una cadena constante pero subsecuentemente podría ser modificado
      para apuntar a otro lugar pero el resultado es indefinido si se trata de modificar el contenido.
<!-- strcpy -->
```c
char amessage[] = "Hola mundo";         // an array
char *pmessage = "Hola mundo";          // a pointer
```

```mermaid
graph LR;

pmessage -->  string1["Hola mundo\0"];
amessge ~~~|=| string2["Hola mundo\0"];

```

## Pointers array, pointers to pointers (Desarrolla, solo se ven este tipos de ejemplos)

* Un ejemplo claro podría ser los arreglos de cadenas. Tambien *argv[] que son los argumentos desde la línea de comandos

```c

char *strings[];
```

```c
static char *name[] = {
    "Illegal month", "January", ...
};
```

## Pointers to functions

* Las funciones no son variables por si mismas pero es posible apuntar hacia ellas.
  Este ejemplo es un apuntador a una función que regresa un entero y tiene dos argumentos que son apuntadores,
  de hecho puedes especificar el tipo de apuntadores pero en este caso se puede dejar abierto con void y pasar
  cualquier tipo. Podríamos hacer una funciones que ejecute cualquier funciones que nosotros le pasemos.

```c
// int (*comp) (void *, void *);

void execute_func(int (*comp)(void *, void *));

exectute_func(funcion_a_ejecutar);

```
<!-- Hablaron de typedef -->


