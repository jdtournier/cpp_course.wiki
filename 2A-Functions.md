# Functions
### Week 2, session 1


# Introduction

- what is a function
- why do we have functions
- brief example
- `main()` as the entry point

A function (sometimes also referred to a *routines* or *procedures*) is a
fundamental concept in programming and mathematics. It is essentially a named,
self-contained block of code or a mathematical rule with well-defined *inputs*
and *outputs* that performs a specific, defined task.

We can use functions to break up the different tasks that our program needs to
perform into distinct blocks of code, for example:
- load some data
- perform some computation
- display results on the terminal
- save the output to file
- ...

Functions provide many advantages, including:
- **breaking up the code** into smaller sections that are easier to organise,
  manage and reason about.
- **allowing code reuse** in different places.
- **reducing maintenance** by ensuring any changes are made only once in the relevant
  function.
- **making the code more readable** by using descriptive names for our functions.

For example, we could write a small function to compute the BMI (as we did [in a
previous example](1B-Variables,-data-types,-and-control-flow#compound-statements)),
defined as follows:

```cpp
float compute_BMI (float weight, float height) 
{
  return weight/(height*height);
}
```

which we can then call as:
```cpp
float bmi = compute_BMI (w,h);
```
in our own code.

Let's see how this works in more detail.

## Calling a function


# Writing a function

## Anatomy of a function

In C++, functions are *declared* using this type of syntax:
```cpp
return_type function_name (arg_type1 arg1, arg_type2 arg2, ...);
```

## The function declaration

- aka *function prototype* or *signature*

The function *declaration* is also often called the *function prototype*. 

It provides the minimum information required to *use* the
function:
- name of function
- argument number and types
- return type


### The return type

- `return_type`: the type of the variable returned by the function. 
  - In C & C++, functions can return one variable of a type of our choosing. 
  - This could be a simple `int`, or a more complex `std::vector<std::string>`

- including `void`

### The function name

- `function_name`: the name that we wish to give to our function. Valid
  characters include all letters (lowercase or uppercase), numbers, and the
  underscore (`_`). 

- naming conventions
  - function names cannot start with a number
  - function names should not start with an underscore, as this is reserved for
    internal use by the C++ standard
  - different naming conventions are in use for different projects. In this
    course, we will tend to use so-called 
    [`snake_case`](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/)
    (lowercase, with words separated by underscores). In general, use whichever
    convention is used by the project you are working on.
  - make sure to use a *descriptive* name! The name should always reflect what
    the function does 


### Function parameters and arguments

- difference between *parameters* (part of function declaration) and
  *arguments* (actual values passed to function via its parameters)

- `arg_typeN argN`: any arguments that should be passed to the function, including
  their type, and what the corresponding variable will be called within your
  function. 
  - Note that functions can (and often do) have no arguments.


## The function definition

- aka *function implementation* or *function body*
- `return`

The function *definition* is also often called the *function implementation* or
*function body*
- it consists of the statements to be executed when the function is invoked
- these statements are enclosed within a *block*, delimited with *braces*
  (`{}`)

The definition can be provided at the point of declaration, but is often
provided elsewhere
- in this case, the definition needs to provide the matching declaration to
  ensure the compiler can unequivocally match the declaration with its matching
definition
- we will cover this later in the course


# Exercises

<br>

> ▶️ function with no argument - e.g. `get_from_user()`

<br>

> ▶️ function with a single argument - e.g. `pow2`

<br>

> ▶️ function with a single argument - e.g. `is_prime()`

<br>

> ▶️ function with two arguments - e.g. `normal_distribution()`

<br>

> ▶️ function with void return type - e.g. `report_value()`



# Variable scope

## Global scope

- unintended side effect or spooky action at a distance.


## Function scope

## Block scope

## Variable shadowing

## When is it OK to use global scope variable?



# How arguments are passed to functions

## Pass by value

<br>

> ▶️ function that modifies its argument, check original is unaffected

<br>


## Pass by reference

<br>

> ▶️ function that modifies its argument, check original is now affected

<br>


## Pass by const reference

Why & when to use it.

Cover more fully when 



# The function stack

## Recursive functions

<br>

> ▶️ function to compute factorial using recursion

<br>

> ▶️ function to compute Fibonacci sequence using recursion

<br>

How to avoid recursion and stack overflow errors

<br>

> ▶️ function to compute factorial without recursion

<br>

> ▶️ function to compute Fibonacci sequence without recursion

<br>



# Function overloading


# Default arguments


# Inline functions




