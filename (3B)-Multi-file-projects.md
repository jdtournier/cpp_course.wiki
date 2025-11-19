This section teaches the principles of separating code into different files for
organization, reusability, and efficient compilation.

# Header Files (`.h` or `.hpp`)

- Purpose of Headers: Introduction to headers as the interface of a module,
  declaring what the module does without showing how it does it.
- Declarations vs. Definitions:
  - Placing function prototypes, class declarations, and constant definitions
    in the header file.
  - Understanding that a declaration only informs the compiler about the
    existence and signature of an entity.

- The `#include` Directive:
  - Difference between using angle brackets (`<...>`) for system/standard
    libraries and quotation marks (`"..."`) for local project files.

- Include Guards:
  - The problem of multiple inclusion and the resulting compilation errors.
  - Using the `#ifndef`, `#define`, and `#endif` directives (or the modern
    `#pragma once`) to prevent a header file from being processed more than
    once.

# Source Files (`.cpp`)

- Purpose of Source Files: Introduction to source files as the implementation
  of a module, containing the actual working code.

- Definitions: Placing the function bodies, method definitions, and global
  variable definitions in the source file.

- Linking Declarations to Definitions: The role of the `#include` directive in
  the source file to pull in the necessary declarations from its corresponding
  header file.

# The Compilation Process

- Separate Compilation: Explaining how C++ projects are compiled in two main steps:
  - Compilation: Each `.cpp` file is compiled independently into an Object File
    (`.o` or `.obj`).
  - Linking: The object files and necessary libraries are combined by the
    linker into the final executable program.

- Understanding Linker Errors: Discussing common errors like:
  - "Undefined reference": Occurs when a declaration exists, but the linker
    cannot find the definition (missing a `.cpp` file or a library).
  - "Multiple definition": Occurs when a definition is incorrectly placed in a
    header file, causing it to be defined in multiple object files.

# Managing the Build (Simple Tools) 

- Manual Compilation (The Long Way): Demonstrating the commands necessary to
  compile and link a two- or three-file project manually using a compiler
  (e.g., `g++ -c file1.cpp`, `g++ -c file2.cpp`, and `g++ file1.o file2.o -o program`).

- Introduction to Build Systems: A brief, high-level overview of why build
  tools like Make or CMake are necessary for larger projects, emphasizing that
  they automate the compilation and linking steps.

- the `build` script provided on this course



## C++ namespaces

[Name collisions](https://en.wikipedia.org/wiki/Name_collision) are a general
problem in computing. Many projects will rely on functionality provided by
other projects, and even within a single project, one part of the code will
rely on functionality provided by some other part of the code. This makes it
difficult to avoid using the same names across different projects!

We can minimise the problem by avoiding global variables. But this doesn't help
with *functions*: regular functions are all declared at global scope! How do we
avoid naming collisions for large projects, especially when they rely on
functions included from other projects? This is where [C++
namespaces](https://www.geeksforgeeks.org/cpp/namespace-in-c/) can help. 

A namespace is essentially a named scope for your function and variable
declarations. We have already been using a namespace from the start: the `std`
namespace. This namespace is where all the functionality provided by the C++
standard is declared. For example, these are both declared within the `std` namespace:
- **`std::vector`:** the `vector` class (a type) declared within the `std` namespace
- **`std::cout`:** a variable (actually of type `std::ostream`) called `cout` declared within the `std` namespace

Accessing members of a namespace is done with the [*scope resolution
  operator*](https://www.geeksforgeeks.org/scope-resolution-operator-in-c/)
(`::`). This operator signifies that the element on the right-hand side is part of
the element on the left-hand side: `std::vector` can be read as "the `vector`
type within the `std` namespace.


The main purpose of C++ namespace is to avoid name collisions, but more
importantly to organise your code into logical units. For example, we may very
well want to declare a variable or function called `count` &ndash; but there is
already a [C++ STL `count()`
algorithm](https://www.geeksforgeeks.org/std-count-cpp-stl/)! Thankfully, it is
declared within the `std` namespace: we can declare our variable or function
`count` without the risk of name collisions with `std::count()`!

### Declaring namespaces

Declaring variables or functions within a namespace is simply a matter of
declaring them *within the scope of our namespace*. For example:
```cpp
namespace debug {

  bool verbose = false;

}
```

This declares a variable `verbose` to be within the `debug` namespace. This
also implicitly declares the `debug` namespace if it hadn't already been
encountered.


### Working with namespaces

Any code also declared within our `debug` namespace can already access our
`verbose` variable directly. When accessing our variable outside of the
`debug` namespace, we can refer to it using its *fully qualified name*:
```cpp
if (debug::verbose)
  ...
```
Alternatively, we can selectively bring one identifier (variable or function)
into the current scope with the `using` declaration:
```cpp
using debug::verbose;

...

if (verbose)
  ...
```

We can also bring *all* identifiers declared in a namespace into the current
scope with the `using namespace` directive: 
```cpp
using namespace debug;

...

if (verbose)
  ...
```

> [!WARNING]
> In practice, the `using namespace` directive is **strongly discouraged**: it
> bring *everything* from that namespace into the current scope, *including*
> variables or functions you might not have known about! This negates the name
> collision benefits that C++ namespaces were meant to address!
>
> It is particularly bad practice to make use of `using namespace` directives
> at *global scope* within *header files*. It is acceptable to use `using
> namespace` within your own `cpp` files, but it would still not be considered
> good practice! 
> 
> However, header files are supposed to be used by other code!  Any such global
> declaration will *pollute* the namespace of any code that `#include`s your
> header. This will affect the entire *translation unit* from the point your
> header is `#include`d, and this can lead to problems due to unexpected naming
> conflicts.


The general recommendation is therefore to avoid the `using namespace`
directive &ndash; especially at *global scope*.  It is much better to use the
fully qualified name, or if it really helps code readability, use the selective
`using` declaration for the specific identifiers you need. However, if you
really must use it, make sure to only use at *function* or *block* scope, where
it can't leak into the global scope of your program.

> [!NOTE]
> In spite of the general recommendation to avoid blanket `using namespace`
> directives, you will find that many (if not most) C++ tutorials make use of
> this directive from the very beginning, starting at 'hello world':
> ```cpp
> #include <iostream>
>
> *using namespace std;
>
> int main() {
>   cout << "Hello World!\n";
>   return 0;
> }
> ```
>
> This brings *everything* declared within the `std` namespace into the
> *global* scope. This does help to keep the code cleaner by avoiding the need
> for `std::` as a prefix for `std::cerr`, `std::vector`, `std::string`, etc.
> This makes it a bit easier when getting started with C++, but given that [its
> use is considered bad
> practice](https://www.geeksforgeeks.org/using-namespace-std-considered-bad-practice/),
> we have decided not to use it on this course to avoid picking up bad habits.






# Debugging functions

```cpp
#define VAR(x) std::cerr << __FILE__ << ", in " << __func__ << "(), line " << __LINE__  << ": " << #x << " = " << x << "\n"
```



# Inline functions & variables
