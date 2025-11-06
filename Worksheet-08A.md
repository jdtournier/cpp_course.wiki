# Template programming: function templates
### Week 7, session 1

This section teaches the concept of generic programming, enabling the creation of functions and classes that operate on data of any type.

# Function Templates

- Concept and Motivation: The need to write a single function definition that can handle multiple data types (e.g., a generic `max` or `swap` function).

- Defining Function Templates:
  - Using the `template <typename T>` or `template <class T>` syntax.
  - `T` as a type parameter (placeholder for a data type).

- Template Instantiation: Understanding how the compiler automatically generates a specific version of the function (e.g., `swap<int>`, `swap<double>`) when it's called.

- Explicit Instantiation: Briefly showing how to explicitly specify the type (e.g., `swap<int>(a, b)`).

# Class Templates

- Concept and Motivation: Applying the generic principle to data structures (e.g., creating a generic `Pair` or a simplified `Vector` that can hold any data type).

- Defining Class Templates:
  - Placing the `template <typename T>` prefix before the class definition.
  - Using the type parameter `T` within the class definition for data members and methods.

- Instantiating Class Templates:
  - Creating objects by explicitly specifying the type upon declaration (e.g., `Pair<std::string, int> user_data;`).
  - Templates with Multiple Parameters: Using multiple type parameters (e.g., `template <typename T1, typename T2>`).

# Working with Templates

- Header-Only Implementation: The necessity of placing template definitions (implementation) in the same header file (.h or .hpp) as their declarations.
  - Reason: The compiler needs the full definition at the point of instantiation (during compilation/linking).

- Non-Type Template Parameters (Brief Mention): Introducing the idea of using constant values (like an integer) as template arguments (e.g., `template <typename T, int Size>`).
  - Example: Creating a fixed-size `Array<int, 10>`.

- Standard Library Connection: Highlighting that the Standard Template Library (STL) containers (like `std::vector`, `std::map`) are all implemented as class templates.


