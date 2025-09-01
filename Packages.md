I am modeling the Cobalt package system on the Go package system, while retaining compatibility with the C++ module system. A cobalt package is essentially a C++ module. But it is similar to a Go package in many ways:

- A Cobalt package is a directory of source files
- The source files are parsed individually, but combined into a single AST to produce an automatically generated package interface unit. The source files may still be considered separate package implementation units and may still be compiled into separate object files.
- Packages may export individual variables, routines, and classes; or they may keep some or all of them internal to the module.
- Packages may import other packages, which are themselves just directories of source files.
- There are no sub-packages, but there is a hierarchy of paths to each package.
- Each package will have an associated implicitly created namespace with the same name as the package. All entities inside the package are part of this namespace.

An executable Cobalt program must have a main package in which the main function is defined. This does create a problem mapping to C++ because in C++, the main function must be defined outside of any package at a global level. There are several ways to deal with this:
- We could make an exception and have the main function and related "top-level" source files defined outside of any package.
- We can consider the main package to be a special or pseudo-package, whereby it gets transpiled to C++ code at the global level (i.e. outside of any C++ module).
- We can just build the main package as is, including the main function, but use a little sleight of hand. Essentially, we can create our own global main function that is the real C++ entry point, but this "real" main function will just call the main function inside the package. In this case, the main function inside the package isn't the actual entrypoint to the program, but from the perspective of the developer, this doesn't really matter. Since the main function inside the package will be inside of a namespace, it will not conflict with the "real" entrypoint main function at global scope.

Visibility
----------

Entities can be declared as public or private. Public entities will get mapped to C++ entities with an export qualifier, while private entities will get mapped to C++ entities without an export qualifier. Variables are implicitly private; if declared without a public or private keyword, they will be assumed private and not exported. On the other hand, routines and classes are implicitly public; if declared without a public or private keyword, they will be assumed public and exported.


Importing Packages
------------------

The `import` keyword is used to import a package into the current scope.

```python
import cobalt.lang.math;
```

This allows you to use entities from the `cobalt.lang.math` package. For example:

```js
var x = cobalt.lang.math.abs(-10);
```

The `as` keyword can be used to import the package with an alias:

```python
import cobalt.lang.math as math;
```

In this case, entities can be used with just the alias prefix:

```js
var x = math.abs(-10);
```

Importing Entities From Packages
--------------------------------

You can import entities from the package with a `use` declaration.

```python
use cobalt.lang.math.abs;
```

You can now use these entities directly.

```js
var x = abs(-10);
```
