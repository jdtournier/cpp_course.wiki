# Multi-file projects
### Week 3, session 2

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


# Debugging functions

```cpp
#define VAR(x) std::cerr << __FILE__ << ", in " << __func__ << "(), line " << __LINE__  << ": " << #x << " = " << x << "\n"
```



# Inline functions & variables
