This section introduces fundamental C++ tools for creating custom, meaningful
data structures beyond basic built-in types.

# Structures (`struct`)

- Concept and Purpose: Defining a `struct` as a way to group related data items
  (members) of potentially different types into a single unit.
  - Analogy: Think of a structure as a complete record, like a student's ID,
  name, and GPA.

- Declaration and Definition:
  - Syntax for defining a structure (`struct Name { ... };`).
  - Declaring variables (instances) of the structure type.

- Accessing Members:
  - Using the dot operator (`.`) to access members of a structure variable.
  - Accessing members through pointers using the arrow operator (`->`).

- Initialization: Different ways to initialize a structure's members (list
  initialization, designated initializers - C++20).

- Structures and Functions: Passing structures to functions (by value, by
  reference, and by constant reference) and returning structures from
  functions.

- `struct` vs. `class` (Brief Note): A brief comparison, highlighting that in
  C++, the only difference is the default access specifier (public for struct,
  private for class).

Make use of the patient data loading problem from session 3A
(Using a string as a stream).

# Enumerations (`enum` and `enum class`)

- Concept and Purpose: Defining a type that consists of a set of named integer
  constants (enumerators).
  - Goal: To improve readability and replace "magic numbers" with descriptive names.

- Traditional Enumerations (`enum`):
  - Syntax and basic usage.
  - The issue of "scoping pollution" (enumerator names leaking into the
    surrounding scope).
  - Implicit conversion of enumerators to `int` and the resulting safety
    concerns.

- Scoped Enumerations (`enum class` - Recommended Modern C++):
  - Introducing the `enum class` syntax.
  - Demonstrating how it prevents scope pollution, requiring the scope
    resolution operator (e.g., `Color::Red`).
  - Highlighting that scoped `enums` are strongly typed, preventing implicit
    conversion to `int`.

- Underlying Type: Specifying the underlying integer type for an enumeration
  (e.g., `enum class Status : short { ... };`).


# Type Aliases (`typedef` and `using`)

- Concept and Purpose: Creating a simpler or more descriptive alias
  (alternative name) for a complex or existing type.
  - Goal: To improve code clarity and maintainability.

- The `typedef` Keyword (Legacy):
  - Syntax and common use cases (e.g., aliasing pointer types, function
    pointers).

- The `using` Keyword (Modern C++):
  - Introducing the preferred modern syntax: `using NewName = ExistingType;`.
  - Demonstrating how `using` is cleaner and more powerful than `typedef`,
    especially with templates (though template usage can be kept simple for an
    introductory course).

- Practical Applications: Using aliases to simplify standard library types
  (e.g., `std::vector<std::string>` to `StringList`).


