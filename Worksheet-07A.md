# Operator overloading
### Week 7, session 1

Operator Overloading is a powerful feature of classes and a key part of making user-defined types behave like built-in types.
This section focuses on enabling user-defined classes to use standard C++ operators (like +, -, <<, >>) in an intuitive and familiar way.

# Fundamentals and Syntax

- Concept and Purpose: Defining new behaviour for existing operators when applied to objects of a user-defined class.
  - Goal: To achieve syntactic sugar and create more readable, intuitive code (e.g., `Vector v3 = v1 + v2;`).

- Syntax: Using the `operator` keyword followed by the operator symbol (e.g., `operator+`, `operator<<`).

- Operators that Cannot be Overloaded: Briefly mention the operators that are forbidden (e.g., `::`, `.` , `.*`, `?:`).

- Rules for Overloading: Discussing limitations, such as maintaining the operator's original arity (unary vs. binary) and precedence.


# Implementing Binary Operators

- Member Function Overloading: Defining binary operators (like `+`, `-`, `*`) as member functions of the class.
  - The left-hand operand is the object itself (`*this`).
  - The right-hand operand is passed as an argument.
  - Returning a new object of the class type to support chaining.

- Non-Member Function Overloading (Friend Functions): 
  - Understanding when an operator must be implemented as a non-member function
    (often when the left-hand operand is not an object of the class, like with
    `cout << object`).
  - Introduction to `friend` functions to grant non-member functions access to the private and protected members of the class.

# Overloading Stream Operators (`<<` and `>>`)

- The Insertion Operator (`<<`):
  - Overloading `operator<<` for output (e.g., printing an object to `std::cout`).
  - Necessity of implementing it as a non-member friend function (since the left operand is `std::ostream&`).
  - Returning a reference to `std::ostream` to allow for chaining (e.g., `cout << obj1 << obj2;`).

- The Extraction Operator (`>>`):
  - Overloading `operator>>` for input (e.g., reading data from `std::cin` into an object).
  - Implementing it as a non-member `friend` function.
  - Returning a reference to `std::istream` for chaining.


# Overloading Unary and Assignment Operators

- Unary Operators: Overloading operators like prefix/postfix increment (`++`) and decrement (`--`).
- Distinguishing the syntax for prefix (`operator++()`) and postfix (`operator++(int)`).

- Assignment Operator (`=`):
  - Understanding the compiler-generated assignment operator.
  - The need for deep copying when class members involve dynamically allocated memory (connecting back to destructors and the Rule of Three/Five).
  - Implementing a robust assignment operator to handle self-assignment (e.g., `obj1 = obj1;`).

# Overloading Comparison Operators

- Overloading relational operators (e.g., `==`, `!=`, `<`, `>`).
- Implementing `==` and deriving other operators (like `!=`) from it to minimize duplicate code.

# Overloading the subscript and parenthesis operators

- Useful to access elements of a container
  - demonstrate using an Image class
- subscript operator can only use a single argument (index) (though this has
  been relaxed in C++23)
- parenthesis operator can be used to implement function objects
  - useful for use with STL algorithms, for example


