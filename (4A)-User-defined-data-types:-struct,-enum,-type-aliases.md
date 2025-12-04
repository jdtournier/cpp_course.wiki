So far, we have been relying on the data types and structures provided to us by the C++ standard: `int`, `float`, `double`, `std::vector`, `std::string`, ... However, C++ encourages us to create our own data types to represent more complex data structures as required by the particular problem we are trying to solve. In this session, we will introduce the various ways we can define our own custom data types.

# Structures (`struct`)

The concept of a `struct` is common to almost all languages. We can define a `struct` as a way to group related data items of potentially different types into a single unit. For example, we can think of a structure as a complete record, grouping a student's ID, name, and GPA together into a single unit. Let's illustrate with an example.

## Declaring a `struct`

We can declare a `struct` using the `struct` keyword, followed by the *name* of the struct, and its contents within braces:
```cpp
struct Student {
  int ID;
  std::string name;
  float GPA;
  std::array<int,3> dob;
};
```
The above defines a new data type called `Student` (a `struct`) to represent a student record, made up of the following *members*: the student ID (an `int`), their name (a `std::string`), their current grade point average (a `float`), and their date of birth (a `std::array` of 3 `int`). 

## Instantiating a variable of type `struct`

We can declare new variables of type `Student`:
```cpp
Student first_student;
```

Note that we can also use our new `struct` in more complex structures, as we would any other type. For example, we can create a `std::vector` of `Student`:
```cpp
std::vector<Student> year1_students;
```

## Accessing members of a `struct`

As we have already seen in other contexts, we can access members of our `struct` using the [dot operator](https://www.geeksforgeeks.org/dot-operator-in-cpp/). We can use this to set or get our member variables:
```cpp
first_student.ID = 2349423;
first_student.name = "Jane Doe";
first_student.GPA = 3.8;
first_student.dob = { 3, 6, 2001 };

std::cout << "student 1 is \"" << first_student.name << "\", born " 
    << first_student.dob[0] << "/" << first_student.dob[1] << "/" << first_student.dob[2] 
    << ", ID " << first_student.ID << "\n";
```
## Initialiasing or assigning using aggregate initialisation

We can also use [aggregate initialisation](https://www.geeksforgeeks.org/aggregate-initialization-in-cpp-20/) to initialise the members of our `struct`. To do this, we place the desired values for each of member of our `struct`, in the order of their declaration within the `struct`, within braces:
```cpp
Student other_student = { 2948532, "John Smith", 3.4, { 28, 4, 2005 } };
```

Note that this syntax can also be used after the initial declaration to assign new values to our `struct`:
```cpp
other_student = { 9324853, "Joe Bloggs", 2.9, { 9, 2, 1998 } };
```

## Specifying default values for `struct` members

To avoid issues with undefined variables, it is a good idea to provide default values for all members, which our members will be set to *unless* we explicitly assign other values (whether using the dot operator or aggregate initialisation). To do this, we can specify the default values in the `struct` declaration:
```cpp
struct Student {
  int ID = 0;
  std::string name;
  float GPA = 0.0;
  std::array<int,3> dob = { 0, 0, 0 };
};
```

> [!TIP]
> In the above, note that we do not need to specify a default value for `name` if we are happy to leave it empty: the `std::string` class is already properly initialised as empty by default anyway (we will see how this is done later when we cover *classes*). 

## Passing `struct` variables to functions

Since a `struct` is just another type of variables, instances of our `struct` can be passed to functions in exactly the same way as before. For example:
```cpp
void print (Student s)
{
  std::cout << "student: \"" << s.name << "\", DOB: " 
      << s.dob[0] << "/" << s.dob[1] << "/" << s.dob[2] 
      << ", ID: " << s.ID << "\n";
}
```

In the example above, we are passing the variable `s` [by value]((2A)-Functions#pass-by-value), which means that our `print()` function receives a complete *copy* of the original. In many cases, we are only accessing the data in a read-only capacity, and creating a full copy is unnecessary and wasteful. In such cases, it is often better to [pass by reference]((2A)-Functions#pass-by-const-reference):
```cpp
void print (const Student& s)
{
  std::cout << "student: \"" << s.name << "\", DOB: " 
      << s.dob[0] << "/" << s.dob[1] << "/" << s.dob[2] 
      << ", ID: " << s.ID << "\n";
}
```
This passes a [reference]((2A)-Functions#introducing-references) to the function, which is just another name for the same variable. This avoids the need to create a copy. The use of the `const` keyword then guarantees that our function will not modify that variable. 

Of course, in cases where we wish to modify the variable, we can pass the value by reference. For example, the following example ensures all the values in our Student record are sensible (maybe to avoid crashing the system if the values are used in subsequent operations):
```cpp
void sanitise (Student& s)
{
  if (s.name.size() > 100)
    s.name.resize (100);
  if (s.ID < 0 || s.ID > 1e8)
    s.ID = 0;
  if (s.dob[0] <= 0 || s.dob[0] > 31)
    s.dob[0] = 1;
  if (s.dob[1] <= 0 || s.dob[1] > 12)
    s.dob[1] = 1;
  if (s.dob[2] < 1900 || s.dob[2] > 2020)
    s.dob[2] = 2000;
}
```
> [!NOTE] 
> The above example is for illustration purposes only: in practice, you would expect a function that changes database records like this to flag it up for follow-up to make sure the values are double-checked by a human and updated to their correct values!

## Returning `struct` variables from functions

Again, variables of some `struct` type can be returned by a function. For example:
```cpp
Student enter_new_record() 
{
  Student s;

  std::cout << "Student name: ";
  std::cin << s.name;
  
  std::cout << "Student DOB: ";
  std::cin >> s.dob[0] >> s.dob[1] >> s.dob[2];

  s.GPA = 0.0;    // <- new student: no grades yet
  s.ID = new_unique_ID();  // <- we assume this function exists elsewhere in the code

  return s;
}
```
You can see from the code above that the function will create a local variable of the return `struct` type (`Student`), and return that. This means that technically, the local variable will need to be *copied* into the variable that will hold the returned value, at the point where the function is used:
```cpp
auto new_student = enter_new_record();
```

In the above call, the local variable `s` in our `enter_new_record()` function *should* be copied into the *different* variable `new_student` in the invoking code. Thankfully, all modern compilers are able to optimise this out by performing [copy elision](https://www.geeksforgeeks.org/cpp/copy-elision-in-cpp/). This means that in practice, there is no loss of performance due to copying the return value &ndash; we don't need to worry about this. 
 
<br>

> ▶️ In a previous exercise, we wrote a function with two separate return values: the result of the calculation, and the number of iterations required to converge to this result. Modify this function to return both values together as a single `struct` type.
>
> [🔍 check your answer](TODO)

<br>

> ▶️ Our code to process patient data currently ignores the patient ID, which is listed as the first entry on each line in the input file. Modify your code by declaring a new `struct` to allow this information to be stored in the program and used to display the patient ID corresponding to each computed mean and standard deviation. 
>
> [🔍 check your answer](TODO)

<br>

> [!TIP]
> When we need to return multiple values from a function, it is often better to define a new `struct` for our return type, and return that: when using this function, it is *much* clearer what is an input and what is an output, and results in fewer surprises for anyone using our function (again, including our future selves) or reading our code. 


# Enumerations (`enum` and `enum class`)

Many projects require us to operate on *categorical* variables. For example, our `Student` class may have a `status` field:
```cpp
struct Student {
  int ID;
  std::string name;
  float GPA;
  std::array<int,3> dob;
  int status;
};
```
The status of the student could include *prospective*, *enrolled*, *interrupted*, *withdrawn*, or *completed*. We could simply introduce the *convention* within our code that each of these is represented by a different integer value for `status`: `status=0` corresponds to *prospective*, `status=1` corresponds to *enrolled*, etc. However, this is very error prone:
- it is not obvious what the status is just by looking at the value (an integer is not easily interpretable, and requires intimate knowledge of what the codes mean)
- there is no way to enforce that the values used are always valid (what if someone sets the `status` to the integer value `1012`, which has no corresponding interpretation?).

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

---

---

# C++ classes

Classes can be thought of an extension of structures
- indeed, in C++, `struct` are also classes!

Classes are user-defined data types that can be used to group data, but also:
- allow the class to provide *member functions* to interact with the data
- provide *access specifiers* to limit access to some or all member variables

Classes are central to Object-Oriented Programming
- a class is essentially a *blueprint* for objects of that type
- a class is used to represent a broadly independent aspect of our program 
- an instance of a class is also referred to as an *object*

We have already used a number of standard classes:
- `std::string`, `std::vector`, `std::ifstream`, ...


## Class member functions or methods

*Methods* or *member functions* are functions that are accessed via an existing *instance* of a class using the [dot operator]((https://www.geeksforgeeks.org/dot-operator-in-cpp/)

You have already been using methods throughout the course so far:
- `s.size();`
- `v.size();`
- `v.push_back();`
- `v.insert();`
- ...

These are a feature of C++ classes
- you can define your own methods for your own classes

## Access specifiers

Member variables or functions can be declared as *public* or *private*

When **public**, the corresponding variable or function can be used from outside
the class

When **private**, the variable or function can only be used within another member
function of the same class

The ability to protect members in this way supports
[*encapsulation*](https://www.geeksforgeeks.org/encapsulation-in-cpp/) and
[*abstraction*](https://www.geeksforgeeks.org/abstraction-in-cpp/)
- *private* data can only be modified using *public* methods:
  - the author of the class can then ensure the *consistency* of the
    internal state of their class (encapsulation)
  - users of the class only need to understand the *abstract*
    interface provided via the *public* methods (abstraction) 

Encapsulation and abstraction are [fundamental features of Object-Oriented
Programming](https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/)
- we will cover them in more detail later in the course, when they will make
  more sense

## Difference between `struct` and `class`

In C++, there is actually very little *practical* difference between `struct` and `class`
- there is however a big *conceptual* difference!

As far as the compiler is concerned, `struct` & `class` are essentially the
same thing
- the only *actual* difference between the two is that *unless otherwise
  specified*:
  - members of a `struct` are *public* by default
  - members of a `class` are *private* by default

Nonetheless, you are encouraged to reserve the use of `struct` for small, lightweight containers with public data members only
- for example, as a way of grouping variables into a single entity that can be
  returned from a function
- do not use a `struct` for anything that should provide an abstract interface, and/or
  where maintaining consistency between member variables is important

&rArr; In general, prefer to define a `class`

## Using classes in our project

We already use plenty of classes in our project:
- `std::string`
- `std::vector`
- `std::vector<std:string>`

These already provide all the functionality we need for our program to function

But what if we need to use our DNA shotgun sequencing algorithm as part of a
broader project?
- it would be better to *encapsulate* the algorithm into a distinct, discrete
  module of some form

&rArr; let's use a class to represent our algorithm!

Let's set up a class called `ShotgunSequencer` to encapsulate our algorithm:
```cpp
class ShotgunSequencer {

};
```
- a class is declared using the keyword `class` 
  - this is similar to declaring a `struct`
- we provide a suitable name for the class
  - this is the name of the *type* &ndash; not an instance
  - there are many conventions for naming &ndash; on this course, we recommend using [PascalCase](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/)
  - it is important to chose a name that clearly expresses what kind of object this class represents
- the contents of the class are then declared between braces
  - don't forget the final semicolon!


Now let's add some data members to our class:

```cpp
class ShotgunSequencer {

  private:
    const int m_minimum_overlap = 10;
    std::string m_sequence;
    std::vector<std::string> m_fragments;
};
```
- we are going to declare our member variables as **private**
  - this is done using the `private` keyword, followed by a colon (`:`)
  - all subsequent declarations will be private
- we can now declare our member variables, in exactly the same way as we did with `struct`
  - there are many naming conventions &ndash; for member variables, we recommend `snake_case` with the `m_` prefix 
- note that member variables can be *default-initialised* as shown
  - we need to initialise `m_minimum_overlap` since we have declared it
    `const` &ndash; we won't be able to modify it later!
  - note: this type of [in-class member
    initialisation](https://isocpp.org/wiki/faq/cpp11-language-classes#member-init)
    was introduced in C++11 

We now need to add *methods* to allow users of our class to interact with it:

```cpp
class ShotgunSequencer {
  public:
    void init (const std::vector<std::string>& fragments);
    bool iterate ();
    void check_remaining_fragments ();

  private:
    const int m_minimum_overlap = 10;
    std::string m_sequence;
    std::vector<std::string> m_fragments;
};
```
- this time, our methods will need to be **public**
  - this is done using the `public` keyword, in much the same way as with `private`
- we can now add our *method declarations*
  - the names of these methods should mirror the actions performed in the algorithm
  - these look like regular function declarations &ndash; but are declared *within the scope* of our `ShotgunSequencer` class
- `.init()` is used to provide the list of fragments to initialise the algorithm
  - it does not need to return anything (return type is therefore `void`)
- `.iterate()` performs a single iteration of the algorithm 
  - it will identify the fragment with the largest overlap, and if found, merge it
  - we return a `bool` to indicate the status of the iteration: 
    <br>&rArr; if `false`, no fragment was found, and the algorithm should stop
- `.check_remaining_fragments()` performs the final check
  - the remaining fragments should all already be contained within the estimated sequence
  - we *could* have decided to return `bool` to indicate the status of the check &ndash; this is a design decision!
  - ... but if any fragments remain, we consider this to be unexpected, but not fatal &rArr; we issue a warning
  - there is therefore to need for a return value &ndash; the return type is also `void`
- note that we don't need to provide any arguments to these methods
  - this is because the class members will all be available within the scope of these methods
  - they will already have full access to the private `m_minimum_overlap`, `m_sequence` and `m_fragments` variables!
 

## Using classes

How do we use our class elsewhere in our code? In `shotgun.cpp`:
```cpp
*#include "shotgun_sequencer.h"

  ...
  auto fragments = load_fragments (args[1]);

  ShotgunSequencer solver;
  solver.init (fragments);
  while (solver.iterate());
  solver.check_remaining_fragments();

  std::cerr << "final sequence has length " << solver.sequence().size() << "\n";
  write_sequence (args[2], solver.sequence());
}
```
- we need to `#include` our new header to ensure the declarations are accessible in this file
- at the apppropriate point, we can create an *instance* of our new `ShotgunSequencer` class
- we use the `.init()` method to supply the list of fragments and initialise the algorithm
- we can now iterate through the algorithm
  - the simplest approach is to use a `while` loop here: we keep going while `iterate()` returns `true`
  - as everything is done within the `.iterate()` method, we can leave the loop empty

Finally, we can perform the final check to ensure all the remaining fragments
are indeed already contained in the final sequence

Note that *we cannot access private members* outside the class:

```cpp
int run (std::vector<std::string>& args)
{
  ...
  std::cout << "final sequence is: " << solver.m_sequence << "\n";
  write_sequence (args[2], solver.sequence());
}
```

- this line will result in a compiler error, similar to:
  ```
  shotgun.cpp: In function ‘void run(std::vector<std::__cxx11::basic_string<char> >&)’:
  shotgun.cpp:35:48: error: ‘std::string ShotgunSequencer::m_sequence’ is private within this context
     35 |   std::cout << "final sequence is: " << solver.m_sequence << "\n";
        |                                                ^~~~~~~~~~
  In file included from shotgun.cpp:8:
  shotgun_sequencer.h:16:17: note: declared private here
     16 |     std::string m_sequence;
        |                 ^~~~~~~~~~
  ```

We have *declared* our methods, but we have not *defined* them! 
<br>Let's create a `shotgun_sequencer.cpp` file to match the corresponding
header:

```cpp
#include <iostream>
#include <algorithm>
#include <format>

#include "fragments.h"
#include "overlap.h"
#include "shotgun_sequencer.h"
#include "debug.h"

void ShotgunSequencer::init (const std::vector<std::string>& fragments)
{ ... }

bool ShotgunSequencer::iterate ()
{ ... }

void ShotgunSequencer::check_remaining_fragments ()
{ ... }
```
As before, we need to `#include` all the necessary headers that declare the functionality we are going to use &ndash; including our new header!

We can now provide the definitions for our methods. As before, we need to start each *definition* by replicating the *declaration*, so that the compiler can match it with the original declaration in the header.
- But there are some clear differences!

The name of each method is now prefixed with the *class name* and the [scope resolution operator](https://www.geeksforgeeks.org/scope-resolution-operator-in-c/)

This is because these definitions are now *outside* the scope of the class declaration (outside the braces within which we declared our member variables and functions).

This is how we can refer to member functions of a class. This essentially means: the `init()` method that was declared within the scope of the `ShotgunSequencer` class 

If we tried to define our methods *without* this scope resolution, the compiler would (rightly) assume that we are defining completely different, *global* functions, that are entirely independent of our `ShotgunSequencer` class!

For example, we would end up with: 
- an unexpected `iterate()` function
  - potentially with *compiler* errors as we try to access member variables
- no *definition* for our `ShotgunSequencer::iterate()` method 
  - leading to *linker* errors at a later stage in the build process (unresolved symbol)

Let's now focus on what will go in the *body* of our functions.

## Method definitions

```cpp
void ShotgunSequencer::init (const std::vector<std::string>& fragments)
{
  m_fragments = fragments;
  if (debug::verbose)
    fragment_statistics (m_fragments);
  m_sequence = extract_longest_fragment (m_fragments);
}
```

Note that we can access the *members* of our class directly within the body of our method
- technically, these are the members of the *current instance* of our class
- each instance will have its own independent version of these variables

Note that we can access the *members* of our class directly within the body of our method
- technically, these are the members of the *current instance* of our class
- each instance will have its own independent version of these variables

We start by copying the list of fragments over from the argument provided (`fragments`) into the corresponding member variable (`m_fragments`)
- note how using a clear naming strategy for class members helps to avoid confusion!

Note that we can access the *members* of our class directly within the body of our method
- technically, these are the members of the *current instance* of our class
- each instance will have its own independent version of these variables

We start by copying the list of fragments over from the argument provided (`fragments`) into the corresponding member variable (`m_fragments`)
- note how using a clear naming strategy for class members helps to avoid confusion!

The rest of the function mirrors what was done in `shotgun.cpp` previously


```cpp
bool ShotgunSequencer::iterate ()
{
  debug::log ("---------------------------------------------------");
  debug::log (std::format ("{} fragments left", m_fragments.size()));

  auto [ overlap, index ] = find_biggest_overlap (m_sequence, m_fragments);

  if (index < 0)
    return false;
  if (std::abs (overlap) < m_minimum_overlap)
    return false;

  debug::log (
      std::format ("fragment with biggest overlap is at index {}, overlap = {}",
      index, overlap));

  merge (m_sequence, m_fragments[index], overlap);
  m_fragments.erase (m_fragments.begin() + index);
  return true;
}
```
This mirrors almost exactly what was previously performed in `shotgun.cpp` &ndash; this time using the member variables (`m_minimum_overlap`, `m_fragments`, `m_sequence`).

The main difference is that we now `return` to indicate success or failure. 

```cpp
void ShotgunSequencer::check_remaining_fragments ()
{
  debug::log (std::format (
        "{} fragments remaining unmatched"
        m_fragments.size()));
  int num_unmatched = 0;
  for (auto& frag : m_fragments) {
    if (m_sequence.find (frag) == std::string::npos)
      ++num_unmatched;
  }

  if (num_unmatched)
    std::cerr << "WARNING: " << num_unmatched << " fragments remain unmatched!\n";
  else
    debug::log ("all remaining fragments matched OK");
}
```
Likewise, the code in `ShotgunSequencer::check_remaining_fragments()` works exactly as it did previously in `shotgun.cpp`

## Getters

There is one final piece required for us to be able to use our `ShotgunSequencer` class:
- a way to retrieve the resulting sequence

For this, we can use a [*getter* method](https://www.geeksforgeeks.org/cpp-getters-and-setters/)

```cpp
class ShotgunSequencer {
  public:
    ...
    const std::string& sequence () const { return m_sequence; }
  private:
    ...
};
```
Let's unpack what is going on here...

This is the *declaration* of our method

We have given our getter method a simple name: `sequence()` 
- note that many style guides would recommend a name such as `get_sequence()` or `getSequence()`
- use whichever [coding standards](https://isocpp.org/wiki/faq/coding-standards) are in use on whichever project you may be contributing to!

Our getter returns a *const reference* to our member variable
- this is a common construct: returning a full-blown copy could rapidly become prohibitive
- returning a `const` reference guarantees our *private* variable remains read-only
  - it cannot be modified from outside the code

Note that our getter method does not take any arguments
- we can simply invoke it as `solver.sequence()`
- this is often the case with getters: they only need to return the corresponding value

The `const` keyword has a special meaning when placed at the end of our method declaration, after the argument list:
- it states that this method cannot modify any of the class members
- calling this method is therefore guaranteed to leave the class itself completely unmodified
- the compiler is responsible for enforcing this

In this case, we have decided to insert the method *definition* right in the class declaration
- this differs from our previous methods, which were defined separately in the corresponding `.cpp` file

This declares the member function implicitly as `inline`
- remember: `inline` means the definition is allowed to appear across multiple *translation units*
- this makes sense for small functions such as getters & setters
- it provides opportunities for the compiler to optimise away the function call 
  - it can simply substitute the *body* of the function where it might otherwise have called the function
- there is now no need to supply the corresponding function definition in a separate `.cpp` file

## Setters

```cpp
class ShotgunSequencer {
  public:
    void init (const std::vector<std::string>& fragments);
    ...
    const std::string& sequence () const { return m_sequence; }
  private:
    ...
};
```
*Setters* perform the opposite action from getters
- they allow users to *set* class parameters
- they typically do not need to return anything, so usually have a `void` return type
- since they modify class members, they cannot be declared `const`

Our `init()` method is in many ways a setter method:
- it sets the (initial) list of fragments
- we could have called this method `set_fragments()` or similar
  - here, we have chosen to call it `init()` since setting the fragment list implicitly (re-)initialises the algorithm

Getters and setters are an important tool to implement *encapsulation*

- the getter can ensure the member variable cannot be modified directly from outside the class

- the setter can perform any additional actions that may be required when modifying member variables
  - for example, our `init()` method (if viewed as a setter method) needs to re-initialise the whole algorithm, including resetting the current estimate of the sequence to the longest fragment in the list
  - simply setting the list of fragments without reinitialising the algorithm would leave the class in an inconsistent state &ndash; breaking encapsulation




---

---

---

---

