PRSE is a C-like language. If you have experience with C or C++, you shouldn't have many problems writing a program with PRSE.

## Primitives
There are 5 primitive types:
 * bool
 * int
 * double
 * char
 * string

## Arrays
Arrays in PRSE can be created for any primitive type, by adding '[]' after the type specifier.

## Variables
Use this syntax to create a variable:
```
let a: int = 20;
```

Note that PRSE uses Resource Acquisition Is Initialization (RAII) principles for variable declaration. If you need to create a variable for later use, you still need to assign it some non-null value.

## Functions
