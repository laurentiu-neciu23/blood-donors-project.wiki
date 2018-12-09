# === Blood donors ===

#### Descriere proiect
   Proiectul este o aplicatie web al carei scop este imbunatatirea procesului curent de donare de sange.<br>
   Cerinta proiectului se gaseste [aici](https://ocw.cs.pub.ro/courses/mps/proiect/proiect-2)

#### Echipa:
  
  1. Nume: Bardac<br> 
     Prenume: Diana<br>
     Grupa: 343C5<br>
     Rol: ProjectManager<br>

  2. Nume: Bouleanu<br>
     Prenume: Bianca<br>
     Grupa: 343C5<br>
     Rol: Developer<br>

  3. Nume: Gogiltan<br>
     Prenume: Aurelia-Cristina-Bianca<br>
     Grupa: 343C5<br>
     Rol: Developer<br>

  4. Nume: Mirescu<br>
     Prenume: Andreea-Alexandra<br>
     Grupa: 343C5<br>
     Rol: Tester<br>

  5. Nume: Neciu<br>
     Prenume: Laurențiu-Florin<br>
     Grupa: 343C5<br>
     Rol: Developer<br>

  6. Nume: Pirvan<br>
     Prenume: Daniel<br>
     Grupa: 343C5<br>
     Rol: Developer<br>

  6. Nume: Uta<br>
     Prenume: Iulia-Alexandra<br>
     Grupa: 343C5<br>
     Rol: Developer<br>

#### Limbaje si tehnologii folosite

1. Java
2. JavaScript
3. CSS
4. React
5. Spring boot
6. Angular
7. JWT(JSON Web Token)

## Coding style

## JavaScript

### Names

### Local variable names
```
lowerCamelCase
```

### Parameter names
```
lowerCamelCase
```

### Packagenames
```
lowerCamelCase
```

### Class names
```
UpperCamelCase
```

### Method names
```
lowerCamelCase
```

## Conventions

### Statements
One statement per line.
Every statement must be terminated with a semicolon.

### Variable declarations
Declare all local variables with either const or let.
One variable per declaration.

### Whitespaces
Tab (set as 2 spaces) indentation.

A single blank line appears between consecutive methods in a class or object literal.
Blank lines at the start or end of a function body are not allowed.

### Arrays

Use trailing commas:

```
const values = [
  'first value',
  'second value',
];
```

Do not use the variadic Array constructor, write:
```
const a1 = [x1, x2, x3];
const a2 = [x1, x2];
const a3 = [x1];
const a4 = [];
```

### JSDoc

General form:
```
/**
 * Multiple lines of JSDoc text are written here,
 * wrapped normally.
 * @param {number} arg A number to do something to.
 */
function doSomething(arg) { … }
```
or

```
/** @const @private {!Foo} A short bit of JSDoc. */
this.foo_ = foo;
```

If a single-line comment overflows into multiple lines, it must use the multi-line style with /** and */ on their own lines.

## Java

### Names

### Local variable names
```
lowerCamelCase
```

### Parameter names
```
lowerCamelCase
```

### Packagenames
```
com.example.deepspace
```

### Class names
```
UpperCamelCase
```

### Method names
```
lowerCamelCase
```

## Conventions

### Statements
One statement per line.
Column limit: 100 characters.

### Variable declarations
One variable per declaration.

### Whitespaces
Tab (set as 2 spaces) indentation.

A single blank line appears between consecutive members or initializers of a class: fields, constructors, methods, nested classes, static initializers, and instance initializers.
Multiple consecutive blank lines are permitted, but never required (or encouraged).

### Arrays

Array initializers: can be "block-like":

```
new int[] {           new int[] {
  0, 1, 2, 3            0,
}                       1,
                        2,
new int[] {             3,
  0, 1,               }
  2, 3
}                     new int[]
                          {0, 1, 2, 3}
```

Do not use C-style array declarations:
The square brackets form a part of the type, not the variable
```
String[] args
```

### Comments

Block comment style:
```
/*
 * This is          // And so           /* Or you can
 * okay.            // is this.          * even do this. */
 */
```

## Resources
[JavaScript](https://google.github.io/styleguide/jsguide.html#naming)
[Java](https://google.github.io/styleguide/javaguide.html)







