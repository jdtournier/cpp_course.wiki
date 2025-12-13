So far, we have been relying on the data types and structures provided to us by the C++ standard: `int`, `float`, `double`, `std::vector`, `std::string`, ... However, C++ encourages us to create our own data types to represent more complex data structures as required by the particular problem we are trying to solve. In this session, we will introduce the various ways we can define our own custom data types.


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
The status of the student could include *prospective*, *enrolled*, *interrupted*, *withdrawn*, or *completed*. We could simply introduce the *convention* within our code that each of these is represented by a different integer value for `status`: for example, `status=0` corresponds to *prospective*, `status=1` corresponds to *enrolled*, etc. However, this is very error prone:
- it is not obvious what the status is just by looking at the value (an integer is not easily interpretable, and requires intimate knowledge of what the codes mean)
- there is no way to enforce that the values used are always valid (what if someone sets the `status` to the integer value `1012`, which has no corresponding interpretation?).

Enumeration types are designed for this purpose. We can define a *type* that can only take on values from the specific set we provide. These values are represented by human-readable *names*, rather than "magic numbers". For example, this is how we would declare the student status:
```cpp
enum Status {
  Prospective, 
  Enrolled, 
  Interrupted, 
  Withdrawn, 
  Completed
};
``` 
which we can then use as the *type* for our `status` variable:
```cpp
struct Student {
  int ID = 0;
  std::string name;
  float GPA = 0.0;
  std::array<int,3> dob = { 0, 0, 0 };
  Status status = Prospective;
};
```
In the above, we've set the default status to `Prospective`. 

Behind the scenes, these `enum` types are actually implemented as regular integers. However, by declaring them this way, we assign a meaningful interpretation to each value, making the code more readable. 

However, this way of declaring enumerations was introduced to the C language back in 1989, and is now considered outdated and comparatively unsafe. Modern C++ introduces an improved version: the `enum class`. To use this, we only need to insert the `class` keyword (or equivalently, `struct`) after `enum`:

```cpp
enum class Status {
  Prospective, 
  Enrolled, 
  Interrupted, 
  Withdrawn, 
  Completed
};
``` 
which we can then use as before:
```cpp
struct Student {
  int ID = 0;
  std::string name;
  float GPA = 0.0;
  std::array<int,3> dob = { 0, 0, 0 };
  Status status = Status::Prospective;
};
```
In the above, you'll note that we prefixed the value `Prospective` with the `Status` enum scope. This is because the value names for an `enum class` variables are now restricted to *scope* of that type (not the global scope as is the case with traditional `enum`). The advantage of this approach is that it reduces the risk of [name collisions]((3B)-Multi-file-projects#why-do-we-need-namespaces) (maybe even between different `enum` variables). For example, we may have a completely different `enum` in our codebase (maybe introduced by including an external library) that declares an `enum RequestStatus`, whose possible values include `Completed`: this would clash with our `enum`. This is no longer an issue when using an `enum class`.

A further advantage of `enum class` is that it is more [type-safe](https://en.wikipedia.org/wiki/Type_safety). It is not possible to convert an `enum class` to its underlying integer, or compare its value to an integer (both of which are allowed using regular `enum`s). This ensures that the values in our variable can only be set using one of its specified values. It also ensures that we cannot compare two different `enum` variables of different types: for example, we cannot compare our student `Status` variable to a different variable of type `RequestStatus` if either of them is declared as an `enum class`, whereas this would be acceptable using regular `enum`s, even if it makes little sense from our program's point of view.

For these reasons, it is strongly recommended to use `enum class` in your own code. 

<br>

> ▶️ Write a program to declare two `enum` using the legacy `enum` declaration: 
> - The first one should represent `MaritalStatus`, with possible values `Single`, `Married`, `Divorced`, and `Widowed`. 
> - The second one should represent `ProbeType`, with possible values `Twin`, `Complex`, and `Array`. 
>
> Write code to create one instance of each of these, and to compare them in an `if` statement. What does the compiler say? Does the program run? Does the result of the comparison make sense? 
> 
> Amend your `ProbeType` to also list the type `Single`. Is this is a problem for your program? 
>
> *[🔍 check your answer](../blob/4A_enum_example/enum_example/enum.cpp)*

<br>

> ▶️ Amend the code you wrote in the previous example to use `enum class` instead. Does this help to allow the code to compile? Does it help to avoid nonsense comparisons?  
>
> *[🔍 check your answer](../blob/4A_enum_class_example/enum_example/enum.cpp) (or check the [diff](../commit/4A_enum_class_example))*

<br>

> ▶️ A few sessions ago, we wrote a small program to output the days of the week, given a number from 1 to 7. Modify this example to use a type alias for the `Weekday`. Add a function to return the `Weekday` given an `int`, and another function to return a human-readable string given a `Weekday`. 
>
> To get started, you'll find the [original code here](../blob/4A_weekday_initial/weekday/weekday.cpp). 
>
> *[🔍 check your answer](../blob/4A_weekday_with_enum/weekday/weekday.cpp) (or check the [diff](../commit/4A_weekday_with_enum))*

<br>


# Type Aliases (`typedef` and `using`)

It is sometimes useful to define a [type alias]() for a type you use throughout your code. There are two main reasons for doing this:
- The type has a complex declaration, for example `std::vector<std::vector<float>>`, which is cumbersome to write, difficult to remember, and does not carry any obvious meaning as to what it is supposed to represent.
- The type is subject to change in the future. For example, we may be using `float` as the default type for our computations, but it is not unlikely that we may need to switch to `double` at some point if we encounter issues with machine precision. 

To deal with this, we can define a *type alias*. These effectively allow us to declare another *name* for the same type &ndash; one that is more expressive and more closely tied to its intended purpose. These come in two forms:


## The `typedef` keyword (legacy)

The traditional way to declare a type alias is using the `typedef` keyword, for example:

```cpp
typedef float ctype;
```
This means that we can now declare variables of type `ctype`, which the compiler will now understand to actually mean `float`.

As another example: 

```cpp
typedef std::vector<std::vector<float>> PatientList;
```
Similarly, this means we can declare variables of type `PatientList`, and the compiler will understand that we actually mean `std::vector<std::vector<float>>`. 


## The `using` keyword 

While you will encounter uses of the `typedef` keyword in older code, it is no longer recommended. Modern C++ instead relies on the `using` keyword. These are the equivalent modern versions for the type aliases declared above:
```cpp
using ctype = float;
```
or:
```cpp
using PatientList = std::vector<std::vector<float>>;
```
While the syntax is sligtly different (note in particular the different order of declaration: the name of the alias now precedes what it represents), they have essentially the same effect. However, the `using` declaration is more flexible, particularly when dealing with templates (we will encounter them later on in the course), and is the recommended approach.

## Why use type aliases?

In the first example above, we can use `ctype` instead of `float` as the type for all the variables involved in our computations, which could span multiple files and many functions. If we ever wish to switch to using `double`, we only need to change that type alias (a one-line change), and recompile the code. The alternative is to search through the entire codebase for all occurrences of the keyword `float`, check whether or not each occurrence is involved in one of the relevant computations (we can't change *all* occurrences, many of them will be in unrelated code!), and replace all relevant occurrences &ndash; a process that is both laborious and error-prone (depending on the size of the project).

In the second example, we can declare our functions as returning a `PatientList`, or declare a new list of patient data using that type. This is much more expressive and less error-prone than using the full original type. 


<br>

> ▶️ amend your `compute_mean` project to make use of type aliases to declare the type used to hold the data values read from file, and the type used to represent the full set of patient data.
>
> Try changing the type used to represent the data value to `double` instead of `float`. Check that your code still work as expected. 
>
> *[🔍 check your answer](../tree/exercise_answers/4A_compute_mean_with_type_aliases/process_patient_data) (or check the [diff](../commit/4A_compute_mean_with_type_aliases))*

<br>


# Structures (`struct`)

The concept of a *struct* is common to almost all languages (MatLab, Python, C, C++, C#, Java, Go, Rust, ...). We can define a *struct* as a way to group related data items of potentially different types into a single unit. For example, we can think of a structure as a complete record, grouping a student's ID, name, and GPA together into a single unit. Let's illustrate with an example.

## Declaring a struct

We can declare a *struct* using the `struct` keyword, followed by the *name* of the struct, and its contents within braces:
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

Note that we can also use our new *struct* in more complex data structures, as we would any other type. For example, we can create a `std::vector` of `Student`:
```cpp
std::vector<Student> year1_students;
```

## Accessing members of a `struct`

As we have already seen in other contexts, we can access members of our *struct* using the [dot operator](https://www.geeksforgeeks.org/dot-operator-in-cpp/). We can use this to set or get our member variables:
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

We can also use [aggregate initialisation](https://www.geeksforgeeks.org/aggregate-initialization-in-cpp-20/) to initialise the members of our *struct*. To do this, we place the desired values for each of member of our *struct*, in the order of their declaration within the *struct*, within braces, separated by commas:
```cpp
Student other_student = { 2948532, "John Smith", 3.4, { 28, 4, 2005 } };
```
Note in the above that the initialisation of the `dob` member variable itself uses aggregate initialisation &ndash; in this case *nested* within the broader initialisation of its parent `struct`.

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

Of course, in cases where we wish to modify the contents of the original variable, we can pass the variable by reference. For example, the following function makes sure that all the values in our Student record are sensible by modifying them if required (maybe to avoid crashing the system if the values are used in subsequent operations):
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

Variables of some `struct` type can also be returned by a function. For example:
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

In the above call, the local variable `s` in our `enter_new_record()` function *should* be copied into the *different* variable `new_student` in the invoking code. Thankfully, all modern compilers are able to optimise out this copy operation by performing [copy elision](https://www.geeksforgeeks.org/cpp/copy-elision-in-cpp/). This means that in practice, there is no loss of performance due to copying the return value &ndash; we don't need to worry about this. 
 
<br>

> ▶️ In a previous exercise, we wrote a function to request the length of the three sides of a triangle, with three separate values to be returned. Modify this function to return all three values together as a single `struct` type.
>
> **[Click here to access the initial project files](../blob/4A_area_of_triangle_init/area_of_triangle/area_triangle.cpp)**
>
> *[🔍 check your answer](../blob/4A_area_of_triangle_with_struct/area_of_triangle/area_triangle.cpp) (or check the [diff](../commit/4A_area_of_triangle_with_struct))*

<br>

> ▶️ In a previous exercise, we wrote a function to compute the square root, with two separate values to be returned: the result of the calculation, and the number of iterations required to converge to this result. Modify this function to return both values together as a single `struct` type.
>
> **[Click here to access the initial project files](../blob/4A_babylonian_sqrt_init/babylonian_sqrt/babylonian_sqrt.cpp)**
>
> *[🔍 check your answer](../blob/4A_babylonian_sqrt_with_struct/babylonian_sqrt/babylonian_sqrt.cpp) (or check the [diff](../commit/4A_babylonian_sqrt_with_struct))*

<br>

> [!TIP]
> When we need to return multiple values from a function, it is often better to define a new `struct` for our return type, and return that: when using this function, it is *much* clearer what is an input and what is an output, and results in fewer surprises for anyone using our function (again, including our future selves) or reading our code. 

<br>

> ▶️ Our `compute_mean` code to process patient data currently ignores the patient ID, which is listed as the first entry on each line in the input file. Modify your code by declaring a new `struct` to allow this information to be stored in the program and used to display the patient ID corresponding to each computed mean and standard deviation. 
>
> *[🔍 check your answer](../tree/exercise_answers/4A_compute_mean_with_struct/process_patient_data) (or check the [diff](../commit/4A_compute_mean_with_struct))*

<br>


# Classes (`class`)

Classes extend the concept of structures by introducing *member functions* (also known as *methods*) to interact with the member variables, and *access specifiers* to limit access to some or all member variables. 

## Overview

Classes are central to Object-Oriented Programming, and are available across [many programming languages](https://en.wikipedia.org/wiki/List_of_programming_languages_by_type#Object-oriented_class-based_languages) (including Java, Python, C++, C#, and even MatLab). A class is a *type*, and can be viewed as a *blueprint* for *objects* of that type. A class is used to represent a broadly independent *component* of our program. In this context, an instance of a class is also referred to as an *object*. You have already used a number of standard classes: `std::string`, `std::vector`, `std::ifstream`, ...

### Class member functions or methods

*Methods* or *member functions* are functions that can be invoked via an existing *instance* of a class using the [dot operator](https://www.geeksforgeeks.org/dot-operator-in-cpp/). You have already been using methods throughout the course so far:
- `s.size();`
- `v.size();`
- `v.push_back();`
- `v.insert();`
- ...

These are a feature of C++ classes. You can define your own methods for your own classes, as we will see shortly. As you've already seen, methods can be used to *query* or *set* properties of their *object*, or manipulate them in some way. They provide a way to specify the *interface* that users of our class are expected to use in their own code.

### Access specifiers

Member variables or functions can be declared as *public* or *private*. When **public**, the corresponding variable or function can be accessed from outside the class &ndash; in can be considered to be part of the *interface* of our class, which users of our class have access to. In contrast, when **private**, the variable or function can only be used within another member function of the same class. It constitutes part of the *implementation* of the class, necessary for the class to perform its intended function, but not intended to be part of the *interface* that users would be expected to use.

To illustrate this concept, a car is expected to have a steering wheel: this is part of its *public interface*, allowing the driver to make use of the car as intended. However, the *implementation* of how the steering actually works might require other internal components (depending on whether the car features electric or hydraulic power steering, or steer-by-wire, etc), which the driver is not expected to interfere with: these are kept *private*.

The ability to protect members in this way supports [*encapsulation*](https://www.geeksforgeeks.org/encapsulation-in-cpp/) and [*abstraction*](https://www.geeksforgeeks.org/abstraction-in-cpp/). Because *private* data can only be modified using *public* methods, the author of the class can ensure the *consistency* of the internal state of their class: this supports *encapsulation*. Users of the class only need to understand the *abstract* interface provided via the *public* methods: this supports *abstraction*. 

Encapsulation and abstraction are [fundamental features of Object-Oriented Programming](https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/). We will cover them in more detail later in the course, when they will make more sense.

### Difference between `struct` and `class`

In C++, there is actually very little *practical* difference between `struct` and `class`. As far as the compiler is concerned, `struct` & `class` are essentially the
same thing. The only *actual* difference between the two is that *unless otherwise   specified*, members of a `struct` are *public* by default, whereas members of a `class` are *private* by default.

However, there is a big *conceptual* difference between the two! You are encouraged to reserve the use of `struct` for small, lightweight containers with public data members only. For example, you could use a `struct` as a way of grouping variables into a single entity that can be returned from a function. But you should do not use a `struct` for anything that should provide an abstract interface, and/or where maintaining consistency between member variables is important. In general, if in doubt, define a `class` rather than a `struct`.

## How to use classes

We have already used plenty of *standard* classes in our projects so far:
- `std::string`
- `std::vector`
- `std::vector<std:string>`

These already provide all the basic functionality we needed for our simple programs. 

We can define a class in exactly the same way as we define a `struct`. Let's illustrate by converting our `Student` example (previously a `struct`) to a `class`:
```cpp
class Student {
    int m_ID = 0;
    std::string m_name;
    float m_GPA = 0.0;
    std::array<int,3> m_dob = { 0, 0, 0, };
};
```

The only difference (so far!) is that we used the keyword `class` instead of `struct`. We can then create an instance of our class (a `myClass` object ) as we would any other variable:
```cpp
int main () 
{
  Student s;

  return 0;
}
```

<br>

> ▶️ Set up a new project, and create a new `classes.cpp` file, including the class declaration and minimal `main()` function shown above. Ensure that the code compiles without errors. 
>
> Modify your code to print the value of our private `m_name` variable (or any other member of our class) from your `main()` function, for example:
> ```cpp
>   std::cout << "value = " << s.m_name << "\n";
> ```
> Does this work as expected?
>
> Try replacing the keyword `class` with `struct`. Does this allow the code to compile? 

<br>

In the above example, the members of our `Student` class are *private*. As mentioned previously, this is the main difference between a `class` and a `struct`: `class` members are private by default. This means we cannot access it directly from any code that is not also a member of our class.

### Access specifiers: public / private

With classes, we have to be more explicit about which members are *public*, and which are *private*. In general, it is common practice to keep our data members private, and provide public *methods* to access and manipulate the different aspects of our object. 

To declare members as public or private, we use the `public` or `private` keyword *within* our class declaration, followed by a colon (`:`) to signal that any member declaration after than point are public or private respectively. To illustrate:

```cpp
class Student {
  private:
    int m_ID = 0;
    std::string m_name;
    float m_GPA = 0.0;
    std::array<int,3> m_dob = { 0, 0, 0, };
};
```
In the example above, adding the `private:` line as shown means all the data members declared after it are now considered private to the class. Since this is already the default for classes, adding that line makes no actual difference to our class. However, it is good practice to be *explicit* about which members are private or public &ndash; you are encouraged to always add this information. 

<br>

> ▶️ Modify your code to add the `private:` line as shown. Does the code compile? 
>
> Now try changing the `private` to `public`. Does this allow the code to compile and run?
>
> What if you move the `public:` line in between the declarations of `m_name` and `m_GPA`, i.e.:
> ```cpp
> class Student {
>    int m_ID = 0;
>    std::string m_name;
>  public:
>    float m_GPA = 0.0;
>    std::array<int,3> m_dob = { 0, 0, 0, };
>};
>```
> Does this still allow you to print out the `m_name` member within the `main()` function? If not, can you understand why?

<br>

In the above example, note that marking all members as `public` effectively means our class is now effectively identical to the equivalent `struct`!

### Member functions (methods)

To be able to interact with our classes, we need to also provide *member functions* (also known as *methods*). Methods can be used to perform all kinds of different operations, and can themselves be *public* (and hence part of the interface that other parts of the code can use), or *private* (and hence only accessible within other member functions).

There are two very common types of methods: *getters* and *setters* (also known as *accessors* and *mutators*), whose purpose to provide access to the data (without allowing any modification to the class contents), or to modify the data (e.g. set some property).

### Getters / accessors

Member functions are commonly provided to allow reading the values in our class. These are often referred to as *getters* or *accessors*. They are by necessity *public*, and declared `const` to explicitly declare their non-modifying nature (which will then be enforced by the compiler). Here is our class with a method to get the student ID:
```cpp
class Student {
  public:
    int get_ID () const { return m_ID; }

  private:
    int m_ID = 0;
    std::string m_name;
    float m_GPA = 0.0;
    std::array<int,3> m_dob = { 0, 0, 0 };
};
```

We can then use this method in our code like this:
```cpp
  std::cout << "Student ID = " << s.get_ID() << "\n";
```
<br>

There a few things to note in the above:

#### Implicit inline member functions

In the above example, you'll note that we declared *and defined* the `get_ID()` method at the same time. When we define a member function within its class, it is implicitly understood to be `inline`. This is useful when declaring lightweight methods such as getters and setters. We will see how to define methods separately later on.


#### `const` methods

In the declaration for the `get_ID()` method, you'll note the addition of the keyword `const` immediately after the argument list. This is how we declare a `const` method. A `const` method only makes sense in the context of a *class*: it means that calling this function will not modify the *contents* of its class. We can safely call this (and other `const`) method as many times as we need to without worrying about it having any impact on its object. 

To illustrate, if we declare an instance of our `Student` class (as declared above), and call our new method on it:
```cpp
Student s;
auto id = s.get_ID();
```
The fact that `get_ID()` is declared `const` means that the specific instance of the class on which it is invoked (`s` in this example) cannot be modified during the execution of `get_ID()`.

In contrast, non-`const` methods may (and typically will) modify data members in some way, as we'll see in the next section.

> [!NOTE]
> If we don't define the method at the same time, the `const` keyword should still appear in the declaration, before the closing semicolon:
> ```cpp
> class Student:
>   public:
>     int get_ID () const;
>    ...
> ```

#### Accessing members within methods

In the implementation of the `get_ID()` method, we are able to access the data member `m_ID` directly. This is one of the aspects of working with classes that can be confusing for beginners, so it's worth spending some time to understand what is going on. 

Remember that the class declaration only declares a *type* &ndash; it provide a *blueprint* for objects of this type. Let's look at our `Student` class as an example:
```cpp
class Student {
  public:
    int get_ID () const { return m_ID; }

  private:
    int m_ID = 0;
    std::string m_name;
    float m_GPA = 0.0;
    std::array<int,3> m_dob = { 0, 0, 0 };
};
```
At this point, there is no instance of `Student` &ndash; there is no memory set aside to hold any of the member variables. We have defined what a `Student` would look like in our program, but we do not yet have any `Student` objects. 

Having declared our class, we can now create as many instances of it as we need:
```cpp
Student s1;
Student s2;
Student s3;
...
```
Each of these objects now has dedicated memory to hold that object's member variables. There will therefore be a variable to hold `s1.m_ID` which is *different* from the corresponding `s2.m_ID` or `s3.m_ID` variables. These variables have the same name within the class, but belong to different *instances* of that class. 

In our methods, we have direct access to the members of our class, but it is important to bear in mind that the actual variable we might be interacting with is the version that belongs to the particular instance of our class that our method has been invoked on. 

In the above example, our `get_ID()` method is defined as returning the `m_ID` member variable &ndash; but no such variable actually exists yet. But once we have created an instance of our class, we also have an instance of that variable &ndash; in fact, we will have one instance of `m_ID` for every instance of the `Student` class. When we invoke the `get_ID()` method, we must do so using an existing instance of our class (`s1` in the above example). This is how the compiler knows which specific instance of the `m_ID` variable we are referring to:
```cpp
Student s1;
std::cout << s1.get_ID() << "\n";   // <- returns the m_ID variable that belongs to s1
``` 

Therefore, even though we refer to `m_ID` in the member function definition, because this is a member variable, it is implicitly understood to refer to the `m_ID` that belongs to the specific *instance* of our class that our method has been invoked on.

<br>

> ▶️ Modify your code to add methods to access all member variables, using the approach shown above. Use these methods to print all the information about the student to the terminal. 
>
> *[🔍 check your answer](../tree/exercise_answers/4A_student_with_getters/student_class) (or check the [diff](../commit/4A_student_with_getters))*

<br>


As you can see, *getters* provide read-only access to your class's data members. Note that you don't need to provide access to *all* data members &ndash; only those that are relevant to the users of your class. It is up to *you* as the developer to decide which aspects of your class need to be accessible, and which are internal to its operation, and can hence be kept entirely private. We'll discuss this in more detail in the next session.



### Setters / mutators

Member functions are also commonly provided to allow *setting* the values in our class. These are often referred to as *setters* or *mutators*. They are also by necessity *public*, but this time cannot be declared `const` since they are designed to *modify* the contents of the class.   
```cpp
class Student {
  public:
    int get_ID () const { return m_ID; }
    ...

    void set_GPA (float GPA) { m_GPA = GPA; }    // <- a setter method

  private:
    int m_ID = 0;
    std::string m_name;
    float m_GPA = 0.0;
    std::array<int,3> m_dob = { 0, 0, 0 };
};
```
Again, we can now use our setter method in our code like this:
```cpp
Student s1;
...
s1.set_GPA (3.5);
```
You can verify for yourself that invoking the `set_GPA()` method does indeed modify the GPA value for the object is was invoked on (`s1` in this example):
```cpp
std::cout << "GPA: " << s1.get_GPA() << "\n";
```
As before, it is very common to declare these methods inline within the class, since they are normally very simple operations &ndash; but there is no requirement to do so. We will see how to declare them outside the class later on.

<br>

> ▶️ Modify your code to add *setter* methods to set all member variables, using the approach shown above. Use these methods to initialise all members of the class to sensible values, and print all the information about the student to the terminal. 
>
> *[🔍 check your answer](../tree/exercise_answers/4A_student_with_setters/student_class) (or check the [diff](../commit/4A_student_with_setters))*

<br>

> ▶️ It might not make sense to allow basic properties of your class to be modified once they've been set. For example, the student ID should not modified after the student has been ewhilentered on the system, unless in exceptional circumstances (for example, an error was made when first registering the student). Other properties are expected to change more regularly (the grade point average, for example). 
> 
> Modify your code to remove the setter methods you added in the previous exercise, leaving only the `set_GPA()` setter. Instead, add a `init()` method to initialise your class, allowing the name, DOB and ID of the student to be set at the same time, with the option to also set the GPA (which should default to zero). 
>
> Use this method to initialise all members of the class to sensible values, and print all the information about the student to the terminal. 
>
> *[🔍 check your answer](../tree/exercise_answers/4A_student_with_init/student_class) (or check the [diff](../commit/4A_student_with_init))*

<br>


## Naming conventions

As [mentioned in previous sessions]((2A)-Functions#the-function-name), there are different conventions guiding the choice of names. Many of the same restrictions apply to class, member and method names as apply to functions. There are however many different conventions, which can vary between different projects. As always, when working on an existing project, you should always adhere to that project's conventions, and avoid introducing inconsistencies in the style of the code. For new projects however, we recommend the following conventions: 

### class Name

Class names are *types*, and are often written using [PascalCase](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/). Their name should be chosen to convey what they are meant to represent as unambiguously as possible, while remaining concise. What constitutes a suitable name will vary between different projects, depending on context and the problem domain.

To illustrate: we want to declare a class to represent per-subject data, which might consist of (for example): age, sex, demographic information, resting heart rate, treatment group, age at diagnosis, etc. 
- `Data`: far too vague to be readily understood.
- `Subject`: not clear this contains study-specific data
- `SubjectInfo`: OK
- `PerSubjectClinicalInformation`: might be OK *if* there is scope for confusion with other types of per-subject data objects &ndash; a bit too long otherwise!

### Data members

Member variables represent *data*, and should be named accordingly. They are typically written using [`snake_case`](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/), and should also convey what they are meant to represent unambiguously and concisely. However, in this case we can take advantage of the fact that they are declared *within their parent class*: this already provides a lot of context to help make sense of them. 

For example, a variable `ID` might not be sufficiently clear on its own, but when placed within the scope of the `Student` class, it is clear that it represents the student's ID &ndash; and that is likely clear enough for our purposes!

In the previous exercises, you'll also note that we have prefixed our member variables with `m_`. It is common practice to label our member variables (especially *private* variables) in some way to distinguish them from arguments and other local variables in our member functions. There are no strong guidelines about this, but it is not uncommon to use the `m_` prefix to identify these variables as *member* variables. This is useful particularly in cases such as the following:
```cpp
class Student {
  public:
    void set_ID (int ID) { ID = ID; }  // <- which one is which ?!?
  private:
    int ID;
};
```

### Methods

Member functions are typically (but not always!) named according the *action* they are meant to perform. They are also typically written using [`snake_case`](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/), although many projects use [CamelCase]() instead.
They should also convey what they are supposed to do unambiguously and concisely. In our previous examples, you'll have seen examples such `set_ID()` and `get_name()`, along with other examples such as `init()`. All of these are named after their corresponding *action*.

## Defining methods outside the class declaration

The simplest way to define a method is inline within the class declaration, as we've done in the examples above. However, this is only really appropriate for small operations. In general, we will need to define our methods outside the class, typically in a separate `cpp` file to allow it to be compiled separately. The same principles apply as when defining functions separately from their declaration, with one big difference: the method is declared within the scope of its parent class, and this is reflected in its name. 

To illustrate, we will update our `Student` class to also keep track of the modules taken by the student so far, along with their weighting towards the final GPA, and the student's mark. To hold this information, we can define a small `struct` for each module:
```cpp
struct ModuleMark
{
   const std::string description;
   float mark, weighting;
};
```
We can then store all the module marks for each student as a `std::vector`:
```cpp
class Student {
    ...
  private:
    ...
    std::vector<ModuleMark> m_marks;
};
```
To make use of this, we need to add a method to add the marks for each module:
```cpp
class Student {
  public:
    ...
    void add_module_mark (const std::string& module_description, float mark, float weighting);
};
```
We should also remove the `set_GPA()` method: the GPA should be computed from the weighted average, it should not be possible to set it manually to a value that is inconsistent with the module marks! Likewise, the `init()` method should not allow the GPA to be set to any value other than zero, and will need to be modified accordingly.

We can now focus on defining the `add_module_marks()` method. To ensure that the computed GPA remains consistent with the module marks, we should make sure that the GPA is updated every time we add module marks. 

To define the method outside of the class, we use the following syntax:
```cpp
void Student::add_module_mark (const std::string& module_description, float mark, float weighting) 
{
  // member function goes here
}
```
Note that the full method name is `Student::add_module_mark()`: this makes it clear that `add_module_mark()` is a member function of the `Student` class. 

> [!TIP]
> A common mistake is to forget to specify the class name, which effectively attempts to define a different standalone function. In our example, if we had written:
> ```cpp
> void add_module_mark (const std::string& module_description, float mark, float weighting) 
> { // ^ this is not a member of Student!
> }
> ```
> The compiler would interpret this as defining a regular function called `add_module_mark()`, completely unrelated to the `Student` class. This can lead to many different types of errors:
> - If the `add_module_mark()` function does not attempt to access member variables of the `Student` class, it may compile without error. But when performing the final linking stage, there will be no `Student::add_module_mark()` member function defined anywhere, and the linker will issue an 'undefined reference' error. 
> - If the `add_module_mark()` function does attempt to access member variables of the `Student` class, the compiler will complain of variables 'not declared in this scope'. 

<br>

> ▶️ Modify your code as suggested above, placing the declaration of the `Student` class within its own `student.h` header, and the definition of the `Student::add_module_mark()` within the corresponding `student.cpp` file. 
>
> Write the implementation for the `Student::add_module_mark()` to add the module marks to the list, and compute the updated GPA. 
>
> *[🔍 check your answer](../tree/exercise_answers/4A_student_add_module_mark/student_class) (or check the [diff](../commit/4A_student_add_module_mark))*

<br>


---

---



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

C++ classes are declared similarly to `struct`s &ndash; indeed, in C++, `struct` are almost the same as classes (there is only one very minor difference, which we'll cover later).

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

