# Working with files, command-line arguments, and error handling
### Week 3, session 1

# File Input/Output (I/O)

This section focuses on reading from and writing to files using the standard C++ libraries.

- Streams Overview:
  - Introduction to C++ streams (iostream) and the concept of input and output.
  - The `fstream` library: `std::ifstream` (input file stream), `std::ofstream`
    (output file stream), and `std::fstream` (input/output file stream).

- Opening and Closing Files:
  - Different ways to open files (constructor, `open()` method).
  - Understanding file modes (e.g., `std::ios::in`, `std::ios::out`,
    `std::ios::app`, `std::ios::binary`).
  - Checking if a file was opened successfully (is_open()).
  - Closing files (`close()`) and RAII (Resource Acquisition Is Initialization)
    with stream destructors.

- Sequential I/O:
  - Reading and writing data using the extraction operator (`>>`) and insertion
    operator (`<<`).
  - Reading text line by line using `std::getline()`.
  - ~~Reading and writing raw blocks of binary data (`read()` and `write()`).~~

- Error Handling in I/O:
  - using `operator!` or `operator bool` methods
  - **extra info:** Checking stream state flags: `fail()`, `bad()`, `eof()`, and `good()`.
  - **extra info:** Clearing stream errors (`clear()`).

# Command-Line Arguments

This topic teaches students how to make their C++ programs interact with the
execution environment by processing arguments passed on the command line.

- The `main()` function Signature:
  - Understanding the standard C++ `main()` function signature with arguments:
    `int main(int argc, char* argv[])`.
- Argument Count (`argc`):
  - Learning what `argc` represents (the number of arguments).
- Argument Values (`argv`):
  - Learning what `argv` represents (an array of C-style strings, or `char*`,
    holding the arguments).
  - Accessing and interpreting the arguments, including the program name
    (`argv[0]`).
- Converting Arguments:
  - Techniques for converting argument strings (e.g., from `char*` or
    `std::string`) into numerical types (e.g., using `std::stoi`, `std::stod`,
    or `std::stringstream`).
- Basic Argument Validation:
  - Checking for the correct number of arguments.
  - Providing helpful usage messages when arguments are missing or incorrect.

# Exception Handling

This section introduces a robust way to manage runtime errors and unexpected
conditions gracefully.

- Motivation and Alternatives:
  - The problem with traditional error handling (e.g., returning magic numbers,
    setting global error codes).
  - Introduction to exceptions as a mechanism for separating error detection
    from error handling.

- The `try`, `catch`, and `throw` Keywords:
  - Defining the code block where exceptions might occur (`try`).
  - Defining the code block to handle a specific type of exception (`catch`).
  - Explicitly generating an exception (`throw`).

- The Standard Exception Hierarchy:
  - Understanding the base class `std::exception`.
  - Common standard exceptions like `std::runtime_error`, `std::out_of_range`, and `std::bad_alloc`.
  - Catching exceptions by reference (e.g., `catch (const std::exception& e)`).
  - Using the `what()` method to retrieve an error description.

- Custom Exceptions:
  - Defining simple custom exception classes that inherit from `std::exception`
    (or a derived class).

- Stack Unwinding and RAII:
  - Understanding the process of stack unwinding when an exception is thrown.
  - The importance of RAII (Resource Acquisition Is Initialization) and
    destructors for resource cleanup when exceptions occur.
  - The use of smart pointers (brief mention) in an exception-safe context.

- Catch-All Handlers:
  - Using the ellipsis (`catch (...)`) to catch any unhandled exception (with
    warnings about its general use).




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



