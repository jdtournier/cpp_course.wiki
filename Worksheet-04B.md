# Basics of Object-Oriented Programming and classes
### Week 4, session 2

This section introduces the foundational principles of Object-Oriented
Programming and how to implement them using C++ class types.

# The Core OOP Pillars

- Objects and Classes:
  - Defining an Object as an instance of a Class.
  - The Class as the blueprint that defines data (attributes) and behavior (methods).
  - Analogy: The class is the cookie cutter, and the objects are the cookies.

- Encapsulation:
  - The principle of bundling data and methods that operate on that data into a single unit (the class).
  - Data Hiding: Protecting data from unauthorized access using access specifiers.

- Access Specifiers:
  - `public`: Members are accessible from outside the class.
  - `private`: Members are only accessible from within the class (the mechanism for data hiding).
  - `protected` (Brief mention, covered fully with Inheritance).

- Abstraction: Focusing on essential features and hiding complex implementation details.

# Defining and Using Classes

- Class Definition: Syntax for defining a class (using the class keyword).
  - Members: Defining Data Members (attributes) and Member Functions (methods/behavior).
  - Creating Objects: Declaring variables (instances) of a class type.
  - Accessing Members: Using the dot operator (.) and arrow operator (->) with objects and object pointers.

# Constructors and Destructors

- Constructors:
  - Special member functions called automatically when an object is created.
  - Purpose: Initialize the object's data members.
  - Default Constructor: A constructor that takes no arguments.
  - Parameterized Constructor: Constructors that take arguments to initialize data.
  - The Initialization List: Using the member initializer list for efficient and explicit member initialization.

- Destructors:
  - Special member functions called automatically when an object is destroyed (goes out of scope).
  - Purpose: Clean up any resources acquired by the object (e.g., memory, files).

- Rule of Zero/Three/Five (Brief Note): A gentle introduction to the idea that if you define a destructor, you often need to define copy/move operations.

# Getters and Setters

- Accessor Functions (Getters): Public methods used to safely retrieve the values of private data members.

- Mutator Functions (Setters): Public methods used to safely modify the values of private data members, often including validation logic.

- The `const` Keyword: Using `const` to mark member functions that do not modify the object's state, improving safety and flexibility.

# Integration and Advanced Syntax

- Implementation in Multiple Files: Reinforcing the previous topic by implementing class declarations in a header file (.h) and definitions in a source file (.cpp).

- The `this` Pointer: Understanding the implicit pointer to the current object within a member function, particularly useful in chained method calls.

- Pointers to Objects: Declaring and using pointers to class objects, and the relationship between the `.` and `->` operators.

