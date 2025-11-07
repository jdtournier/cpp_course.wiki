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


