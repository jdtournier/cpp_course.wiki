# Functions
### Week 2, session 1


# Introduction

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

This example may not seem very useful (we could have simply written `float bmi
= w/(h*h);` directly!), but it already illustrates a few key points:
- The *intention* of the code is clearer: other people looking at your code
  may not know that BMI is calculated as $w/h^2$. By writing a function, it
 becomes much clearer what this code is doing.
- We can use the `compute_BMI()` function in other places, without needing to
  remember *how* it is computed and duplicating the code.
- If we make a mistake in our computation (maybe we used the wrong expression),
  or the calculation needs to be updated in the future (maybe the WHO decides
  that the BMI should be computed slightly differently), we only need to modify
  the function in this one location, regardless of how many times we have invoked
  it. If we had simply duplicated the code everywhere it was needed, we would
  need to modify every instance where BMI is calculated &ndash; and hope we
  haven't missed any in the process!

Let's see how this works in more detail.


## Calling a function

Before going through the process of defining your own functions, it's important
to know how to *call* or *invoke* an existing function. If you've done the
exercises from the previous session, you should already have used a few
functions: `std::abs()` and `std::sqrt()`. These are simple functions that
expect a single value as their sole argument, and return the value of the
result, for example:

```cpp
float x = std::sqrt (4.84);
```
Here, the floating-point value `4.84` is passed as the *argument* to the
function `std::sqrt()`. This returns the expected result (`2.2`), which can
then be used in further expressions. In our example, the return value of
`sqt::sqrt(4.84)` is substituted in the subsequent *assignment*, as if we had
written:
```cpp
float x = 2.2;
```

Functions can be used to build more complex expressions by combining them
using operators or composing them through nested function calls. For example:
```cpp
float y = -0.751929;
float x = 0.2341;
x += std::sqrt (0.1 + std::abs (y));
```
For the above example, the program will first compute `std::abs(y)`, which
returns `0.751929`:
```cpp
x += std::sqrt (0.1 + 0.751929);
```
The addition is evaluated next, which returns `0.851929`:
```cpp
x += std::sqrt (0.851929);
```
Next, the `std::sqrt (9.851929)` is evaluated, which returns `0.923`:
```cpp
x += 0.923;
```
Finally, the addition assignment operator is invoked, and `x` is assigned the
value `1.1571`.

<br>

> ▶️ Write a small C++ program to prompt the user for the value of $x$, then
> compute and display on the terminal the result of the expression:
>
> $$ r = \sqrt{ \frac{2\pi}{|x|} } \exp{\left( 2 \sin^2{(0.1 x)}\right) }$$
>
> *[🔍 check your answer](_Solutions-2A-Functions#using-functions)*

<br>


# Writing a function

You may have noticed that you have already been defining a function right from
the very start: the `main()` function. This is the entry point for any program,
and therefore must be defined in every program, which is why we've had to
define it even for the simple 'Hello World' case. Let's take a closer look.

## Anatomy of a function

In C++, functions are *declared* and *defined* using this type of syntax:
```cpp
return_type function_name (arg_type1 arg1, arg_type2 arg2, ...)
{
  // code to be executed
}
```

For example, we have so far defined our our `main()` function as:
```cpp
int main()
{
  // our program
}
```
This declares a function called `main`, which does not expect any arguments,
and returns a integer, and then proceeds to define exactly what this function
does. We can declare and define other functions in much the same way.

Note that there is a difference between *declaration* and *definition*, as
explained below.

## The function declaration

The function *declaration*, also known as the *function prototype* or *function
signature*, provides the minimum information required to *use* the
function, namely:
- the name of function,
- the number of parameters, along with their type,
- the type of the return value.

A declaration can be made on its own *without* defining what the function does
&ndash; in other words, without providing the body of the function (the
function *definition*). For the example above, this would correspond to:
```cpp
return_type function_name (arg_type1 arg1, arg_type2 arg2, ...);
```
Note the lack of the code block providing the code to be executed, and the use
of a semicolon instead to end the statement.

Functions are very often declared in header files, *separately* from their full
definition. We will see how this works later on when we discuss how to split
projects across several files. The motivation for doing this is that it allows
us to provide just the essential information to allow other parts of the code
to make use of our function, while hiding away the details of *how* the function
is implemented in separate files that can be compiled separately.

Let's look at the different parts of the function declaration more closely:

### The return type

Every function returns one variable of the specified *return type*, and this is
typically the first part of the function declaration. The return type is
specified by the programmer who wrote the function, and will depend on what the
function does.  For example, a function to compute the value of a polynomial
would be expected to return a floating-point value, either as a `float` or a
`double` (if higher precision is required). A function to find the highest
prime number smaller than some value would return an integer type: an `int`,
`unsigned int` or maybe a `long int`. Later on, we will introduce more complex
data types, which can also be used as the function return type.

As a special case, the return type can be specified as `void`, which indicates
that the function does not return anything. 

In C & C++, a function can only return a single variable of the stated type.
However, we will soon learn about ways to define more complex *compound* data
types that can be used as containers for more than a single variable, and these
*can* be used as the return type. We will cover this later on.

### The function name

The function name is the next part of the function declaration, and allows the
programmer to ascribe an expressive and meaningful interpretation to their
function. Good programmers will take great care when choosing names for their
functions, to make sure they convey their intention as clearly and concisely as
possible, which improves the readability (and hence maintainability) of any
code that *invokes* this function.

There are several restrictions regarding the naming of functions: 
- The function can only include valid characters, including all letters
  (lowercase or uppercase), numbers, and the underscore (`_`). 
- A function cannot *start* with a number. 
- A function name cannot include any characters that could be
  interpreted as an *operator*. For example, `compute-expression()` would be
  interpreted as 'subtract the result of function `expression()` from the
  variable `compute`, rather than as a single call to the function
  `compute-expression()`. This applies to all the other operators (`+`, `*`,
   `/`, `:`, ...).
- function names should not start with an underscore, as this is reserved for
  internal use by the C++ standard.

In addition, there are several *conventions* that are widely followed:
- Make sure to use a *descriptive* name! The name should always reflect what
  the function does.
- It is common practice for function names to correspond to *actions*, for
  example, `load_data()`, `calculate_value()`, `get_property()`,
  `set_parameter()`, ... This makes sense given that functions are intended to
  perform some action, in contrast to *variable* names, which correspond to
  pieces of data.
- Different projects often use different conventions for how function names are
  formatted. On this course, we will tend to use so-called 
  [`snake_case`](hps://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/)
  (lowercase, with words separated by underscores), which is probably the
  most widely used convention. However, other conventions exist, such as
  `camelCase` or `PascalCase`. In general, use whichever convention is used by
  the project you are working on.

<br>

> ▶️ We need to write a function to compute the area of a triangle, given the
> coordinates of its three vertices. What would be a good name for this
> function?
>
> What do you think of the following candidate names:
> - `area()`
> - `A()`
> - `calculation()`
> - `do_calculation()`
> - `get_area()`
> - `compute_area_of_triangle()`
>
> *[🔍 check your answer](_Solutions-2A-Functions#function-names)*

<br>

### Function parameters and arguments

Following the function name, the parameter list should be provided within
parentheses (`()`). Note that these brackets must be present even if the
parameter list is empty (the function expects no arguments) &ndash; otherwise
the compiler will interpret your statement as a *variable* declaration!

The parameter list consists of the *type* of each parameter, followed by the
name of the variable that will hold the value provided when the function is
called. For example, a function with a single parameter might look like this:
```cpp
float logit (float p)
{
  return std::log (p / (1.0-p));
}
```
In this example, the function expects a single argument of type `float`. The
caller might invoke the function as:
```cpp
float prob_A = 0.412;
float log_odds_A = logit (prob_A);
```
In this example, the variable `prob_A` is passed as the single *argument* to
the `logit()` function, and the *value* stored in `prob_A` will be copied into
the parameter `p`. The code for the function will then be executed, and the
variable `p`, now containing the value provided as the argument, will be
available for use within the function *block*.

Note that the variable holding the argument value in the calling code
(`prob_A`) is named differently than the variable holding the argument value
within the function itself (`p`). This makes sense, since we need to write the
code for the function before we can use it, and the function code cannot know
what variable(a) might be used to stored the arguments that the calling code
will be providing. Indeed, the function may be called from many different part
of the program, each over providing the arguments using different variables
with different names.

A function can accept more than one argument, for example:
```cpp
double length (double a, double b)
{
  return std::sqrt (a*a + b*b);
}
``` 
Here, the `length()` function expects two arguments, both of type `double`, and
returns the length of the vector with components *(a, b)*. In the calling code,
the function might be invoked as:
```cpp
float side_x = 3.0;
float side_y = 4.0;
float hypothenus = length (side_x, side_y);
```





> [!NOTE]
> Technically, *parameters* refer to the list in the function
> declaration, and are merely variables that act as placeholders for the values
> provided by the function caller at the point of invocation. The *arguments*
> refer to the values or variables provided by the caller of the function in
> the invoking code. However, in practice the terms *arguments* and
> *parameters* are often used interchangeably in casual interactions. 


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




