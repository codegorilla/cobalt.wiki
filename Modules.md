I am modeling the Cobalt module system on the Go package system. A Cobalt module is similar to a Go package in many ways:

- A Cobalt module is a directory of source files
- The source files are parsed individually, but combined into a single AST prior to semantic analysis (and subsequent code generation).
- Modules may export individual variables, routines, and classes; or they may keep some or all of them internal to the module.
- Modules may import other modules, which are themselves just directories of source files.
- There are no sub-modules, but there is a hierarchy of paths to each module.
- Each module will have an associated implicitly created namespace with the same name as the module. All entities inside the module are part of this namespace.

An executable Cobalt program must have a main module in which the main function is defined. This does create a problem mapping to C++ because in C++, the main function must be defined outside of any module at a global level. There are several ways to deal with this:
- We could make an exception and have the main function and related "top-level" source files defined outside of any module.
- We can consider the main module to be a special or pseudo-module, whereby it gets transpiled to C++ code at the global level (i.e. outside of any C++ module).
- We can just build the main module as is, including the main function, but use a little sleight of hand. Essentially, we can create our own global main function that is the real C++ entry point, but this "real" main function will just call the main function inside the module. In this case, the main function inside the module isn't the actual entrypoint to the program, but from the perspective of the developer, this doesn't really matter. Since the main function inside the module will be inside of a namespace, it will not conflict with the "real" entrypoint main function at global scope.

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

Instead of importing a package, you can import entities from the package.

```python
from cobalt.lang.math import abs, cos, sin, tan;
```

You can now use these entities directly.

```js
var x = abs(-10);
```



