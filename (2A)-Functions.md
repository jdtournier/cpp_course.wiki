[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# Introduction

A function (sometimes also referred to as a *routine* or *procedure*) is a fundamental concept in programming and mathematics. It is essentially a named, self-contained block of code or a mathematical rule with well-defined *inputs* and *outputs* that performs a specific, defined task.

We can use functions to break up the different tasks that our program needs to perform into distinct blocks of code, for example:
- load some data
- perform some computation
- display results on the terminal
- save the output to file
- ...

Functions provide many advantages, including:
- **breaking up the code** into smaller sections that are easier to organise, manage and reason about.
- **allowing code reuse** in different places.
- **reducing maintenance** by ensuring any changes are made only once in the relevant function.
- **making the code more readable** by using descriptive names for our functions.

For example, we could write a small function to compute the BMI (see [our previous example]((1B)-Variables,-data-types,-and-control-flow#bmi-example)), defined as follows:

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

This example may not seem very useful (we could have simply written `float bmi = w/(h*h);` directly!), but it already illustrates a few key points:
- The *intention* of the code is clearer: other people looking at your code may not know that BMI is calculated as $w/h^2$. By writing a function, it becomes much clearer what this code is doing.
- We can use the `compute_BMI()` function in other places, without needing to remember *how* it is computed and duplicating the code.
- If we make a mistake in our computation (maybe we used the wrong expression), or the calculation needs to be updated in the future (maybe the WHO decides that the BMI should be computed slightly differently), we only need to modify the function in this one location, regardless of how many times we have invoked it. If we had simply duplicated the code everywhere it was needed, we would need to modify every instance where BMI is calculated &ndash; and hope we haven't missed any in the process!

Let's see how this works in more detail.


## Calling a function

Before going through the process of defining your own functions, it's important to know how to *call* or *invoke* an existing function. If you've done the exercises from the previous session, you should already have used a few functions: `std::abs()` and `std::sqrt()`. These are simple functions that expect a single value as their sole argument, and return the value of the result, for example:

```cpp
float x = std::sqrt (4.84);
```
Here, the floating-point value `4.84` is passed as the *argument* to the function `std::sqrt()`. This returns the expected result (`2.2`), which can then be used in further expressions. In our example, the return value of `sqt::sqrt(4.84)` is substituted in the subsequent *assignment*, as if we had written:
```cpp
float x = 2.2;
```

Functions can be used to build more complex expressions by combining them using operators or composing them through nested function calls. For example:
```cpp
float y = -0.751929;
float x = 0.2341;
x += std::sqrt (0.1 + std::abs (y));
```
For the above example, the program will first compute `std::abs(y)`, which returns `0.751929`:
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

> ▶️ Write a small C++ program to prompt the user for the value of $x$, then compute and display on the terminal the result of the expression:
>
> ![$$ r = \sqrt{ \frac{2\pi}{|x|} } \exp{\left( 2 \sin^2{(0.1 x)}\right) }$$](assets/eqn_2A.png)
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/using_functions/main.cpp)*

<br>


# Writing a function

You may have noticed that you have already been defining a function right from the very start: the `main()` function. This is the entry point for any program, and therefore must be defined in every program, which is why we've had to define it even for the simple 'Hello World' case. Let's take a closer look.

## Anatomy of a function

In C++, functions are *declared* and *defined* using this type of syntax:
```cpp
return_type function_name (arg_type1 arg1, arg_type2 arg2, ...)
{
  // code to be executed
}
```

For example, we have so far defined our `main()` function as:
```cpp
int main()
{
  // our program
}
```
This declares a function called `main`, which does not expect any arguments and returns a integer, and then proceeds to define exactly what this function does. We can declare and define other functions in much the same way.

Note that there is a difference between *declaration* and *definition*, as explained below.

## The function declaration

The function *declaration*, also known as the *function prototype* or *function signature*, provides the minimum information required to *use* the function, namely:
- the name of function,
- the number of parameters, along with their type,
- the type of the return value.

A declaration can be made on its own *without* defining what the function does &ndash; in other words, without providing the body of the function (the function *definition*). For the example above, this would correspond to:
```cpp
return_type function_name (arg_type1 arg1, arg_type2 arg2, ...);
```
Note the lack of the code block providing the code to be executed, and the use of a semicolon instead to end the statement.

Functions are very often declared in header files, *separately* from their full definition. We will see how this works later on when we discuss how to split projects across several files. The motivation for doing this is that it allows us to provide just the essential information to allow other parts of the code to make use of our function, while hiding away the details of *how* the function is implemented in separate files that can be compiled separately.

Let's look at the different parts of the function declaration more closely:

### The return type

Every function returns one variable of the specified *return type*, and this is typically the first part of the function declaration. The return type is specified by the programmer who wrote the function, and will depend on what the function does.  For example, a function to compute the value of a polynomial would be expected to return a floating-point value, either as a `float` or a `double` (if higher precision is required). A function to find the highest prime number smaller than some value would return an integer type: an `int`, `unsigned int` or maybe a `long int`. Later on, we will introduce more complex data types, which can also be used as the function return type.

As a special case, the return type can be specified as `void`, which indicates that the function does not return anything. 

In C & C++, a function can only return a single variable of the stated type.  However, we will soon learn about ways to define more complex *compound* data types that can be used as containers for more than a single variable, and these *can* be used as the return type. We will cover this later on.

#### The `auto` keyword

We saw in the last session that the `auto` keyword can be used to declare a variable while relying on the compiler to deduce its type from the context. This can be very convenient when assigning the return value of a function to a new variable. For example:
```cpp
auto bmi = compute_bmi (w, h);
```
In the example above, we have already declared the function `compute_bmi()` as returning a `float`. The compiler can therefore deduce that the variable `bmi` should be declared as a `float`. 

While the example above is relatively trivial (we could after all simply look out the function declaration ourselves to work out that it returns a `float`!), it becomes much more useful when dealing with more complex types, as we'll see in subsequent sessions.


### The function name

The function name is the next part of the function declaration, and allows the programmer to ascribe an expressive and meaningful interpretation to their function. Good programmers will take great care when choosing names for their functions, to make sure they convey their intention as clearly and concisely as possible, which improves the readability (and hence maintainability) of any code that *invokes* this function.

There are several restrictions regarding the naming of functions: 
- The function can only include valid characters, including all letters (lowercase or uppercase), numbers, and the underscore (`_`). 
- A function cannot *start* with a number. 
- A function name cannot include any characters that could be interpreted as an *operator*. For example, `compute-expression()` would be interpreted as "subtract the result of function `expression()` from the variable `compute`", rather than as a single call to the function `compute-expression()`. This applies to all the other operators (`+`, `*`, `/`, `:`, ...).
- function names should not start with an underscore, as this is reserved for internal use by the C++ standard.

In addition, there are several *conventions* that are widely followed:
- Make sure to use a *descriptive* name! The name should always reflect what the function does.
- It is common practice for function names to correspond to *actions*, for example, `load_data()`, `calculate_value()`, `get_property()`, `set_parameter()`, ... This makes sense given that functions are intended to perform some action, in contrast to *variable* names, which correspond to pieces of data.
- Different projects often use different conventions for how function names are formatted. On this course, we will tend to use so-called [`snake_case`](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/) (lowercase, with words separated by underscores), which is probably the most widely used convention. However, other conventions exist, such as `camelCase` or `PascalCase`. In general, use whichever convention is used by the project you are working on.

<br>

> ▶️ We need to write a function to compute the area of a triangle, given the  coordinates of its three vertices. What would be a good name for this function?
>
> What do you think of the following candidate names:
> - `area()`
> - `A()`
> - `calculation()`
> - `do_calculation()`
> - `get_area()`
> - `compute_area_of_triangle()`
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_names.md)*

<br>

### Function parameters and arguments

Following the function name, the parameter list should be provided within parentheses (`()`). Note that these brackets must be present even if the parameter list is empty (the function expects no arguments) &ndash; otherwise the compiler will interpret your statement as a *variable* declaration!

A function that takes no arguments might be one to request input from the user, for example:
```cpp
float request_weight_from_user ()
{
  float weight;
  std::cout << "Please enter your weight: ";
  std::cin >> weight;
  return weight;
}
```
which can be called as:
```cpp
float w = request_weight_from_user();
```

More commonly, functions will expect one or more arguments to be provided, in which case these will feature in the parameter list. The parameter list consists of the *type* of each parameter, followed by the name of the variable that will hold the value provided when the function is called. For example, a function with a single parameter might look like this (the [logit function](https://en.wikipedia.org/wiki/Logit)):
```cpp
float logit (float p)
{
  return std::log (p / (1.0-p));
}
```
In this example, the function expects a single argument of type `float`. The caller might invoke the function as:
```cpp
float prob_A = 0.412;
float log_odds_A = logit (prob_A);
```
In this example, the variable `prob_A` is passed as the single *argument* to the `logit()` function, and the *value* stored in `prob_A` will be copied into the parameter `p`. The code for the function will then be executed, and the variable `p`, now containing the value provided as the argument, will be available for use within the function *block*.

Note that the variable holding the argument value in the calling code (`prob_A`) is named differently than the variable holding the argument value within the function itself (`p`). This makes sense, since we need to write the code for the function before we can use it, and the function code cannot know what variable(s) might be used to stored the arguments that the calling code will be providing. Indeed, the function may be called from many different part of the program, each one providing the arguments using different variables with different names.

A function can accept more than one argument, for example:
```cpp
double length (double x, double y)
{
  return std::sqrt (x*x + y*y);
}
``` 
Here, the `length()` function expects two arguments, both of type `double`, and returns the length of the vector with components *(x, y)*. In the calling code, the function might be invoked as:
```cpp
float side_x = 3.0;
float side_y = 4.0;
float hypothenus = length (side_x, side_y);
```

> [!NOTE]
> Technically, *parameters* refer to the list in the function declaration, and are merely variables that act as placeholders for the values provided by the function caller at the point of invocation. The *arguments* refer to the values or variables provided by the caller of the function in the invoking code. However, in practice the terms *arguments* and *parameters* are often used interchangeably in casual interactions. 


## The function definition

The function *definition*, also called the *function implementation* or *function body*, contains the actual code that executes when the function is called. It consists of:

- A series of C++ statements enclosed in *braces* (`{}`), forming a code block.
- A `return` statement that specifies the value to return (matching the declared return type). For `void` functions, the final `return;` statement is optional.

The definition can be provided immediately after the declaration, or separately elsewhere in the code. When the definition is separate from the declaration, it must include the full function signature again to match the earlier declaration.



# Exercises

Have a go at the following exercises. Pay special attention to your *function declaration*: 
- Does the function return a value of an appropriate type?
- Is the function name appropriate? Does it convey sufficient meaning to make sense in the context where it might be used? If the name formatted according to the expected conventions?
- Are the arguments right? Have you used the correct types? Do you have the right number of arguments?

Also check that your function returns the expected value in all cases. Don't hesitate to code to your `main()` function to verify everything works as expected!

<br>

> ▶️ Write a C++ function to prompt the user for a floating-point value between 5 and 100, read this value from the terminal, validate it, and return the value if within the bounds specified. If out of bounds, the user should be prompted again using a suitable value is entered. 
>
> Add a `main()` function to test and demonstrate your function.
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_to_get_value_from_user/main.cpp)*

<br>

> ▶️ Write a small C++ function called `pow2()` to compute the square of its input, assumed to be of type `double`. 
>
> Add a `main()` function to test and demonstrate your function.
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_to_square_input/main.cpp)*

<br>

> ▶️ Write a small C++ function to check whether its single integer argument is a prime number.
>
> Add a `main()` function to identify and print out the first 50 prime numbers.
> 
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_to_check_for_prime/main.cpp)*

<br>

> ▶️ Write a small C++ function to compute the sinc function of width *a*, evaluated at *x*:
>
> $$ \text{sinc}_a (x) = \begin{cases}
> \frac{\sin(\pi x/a)}{\pi x/a} & \text{if  } x \neq 0 \\
> 1 & \text{otherwise} 
> \end{cases}
> $$
>
> Add a `main()` function to test and demonstrate your function.
> 
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_to_compute_sinc/main.cpp)*

<br>

> ▶️ Write a small C++ function to report the final result of a heart rate computation to the terminal. Your function should report the measured heart rate, the threshold against which it is being compared (a user-supplied parameter, which should be passed to the function as an argument) and note whether the heart rate exceeds that threshold.
>
> Add a `main()` function to test and demonstrate your function.
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_to_report_heart_rate/main.cpp)*

<br>


# Variable scope

At this point, it's important to understand the concept of the *scope* of variables: this dictates which parts of the code can access that variable, and also determines the *lifetime* of that variable. 

## Global scope

Variables declared at *global scope* are declared outside of any functions, and are accessible anywhere within the code, whether within a function, or some other code block. The only condition is that the variable must have been declared *before* the point of use. 

In the toy example below, we declare a global `bool` variable called `debug_mode`, which can be accessed anywhere. Here, this variable determines whether we want to save all the intermediate outputs of our program to file to allow us to debug what might be going wrong (a common requirement...). It is set to `false` by default (at the point of the declaration, line 3), but in `main()`, we ask the user whether they want to enable this mode (we'll see better ways to deal with this in later sessions). 
```cpp
#include <iostream>

bool debug_mode = false;

void process_data (...)
{
  // do what needs to be done

  if (debug_mode) {
    // save all intermediate data to file so we can debug everything
  }

  // carry on with processing...
}

int main ()
{
  std::cout << "Enable debug mode? (1=y/0=n) ";
  int response;
  std::cin >> response;
  if (response != 0)
    debug_mode = true;

  // load data, etc...

  process_data (data);

  return 0;
}
```

Global variables are accessible anywhere in the code, and their *lifetime* is also tied to the program as a whole. Global variables will be *instantiated* before `main()` is run, and *destroyed* after `main()` returns. 

In general, global variables are **strongly discouragedi**: they introduce scope for state changes that may affect how different part of the program operate, and make it difficult to ensure predictable behaviour (see e.g. [this article](https://embeddedartistry.com/fieldatlas/the-problems-with-global-variables/) for details). Issues introduced by the use of such global variables are often referred to as *unintended side effects*, and sometimes as [spooky action at a distance](https://en.wikipedia.org/wiki/Action_at_a_distance_%28computer_programming%29).

There are however some exceptions to this rule:
- for constants (in which case they would also be declared `const`)
- when the variable represents something that is truly unique within your program. In the example above, the global variable represents a special mode that the program can operate in &ndash; there can only be one such mode for the program, anything else would make no sense. 

## Function scope

More generally, we will be declaring variables at *function scope*.  Such variables are often referred to as *local variables*.  This includes variables declared within the *definition* (implementation) of the function, as well as all parameters of the function. In the example below, the variables `a`, `b`, `x` & `y` are all *function scope* variables:
```cpp
#include <iostream>
#include <cmath>

float myfunction (float a, float b)
{
  float x = std::pow (a, b);
  float y = std::exp (a*b);
  return std::max (x,y);
}

int main ()
{
  float val1, val2;
  std::cout << "Enter values for a & b: ";
  std::cin >> val1 >> val2;

  std::cout << "value is: " << myfunction (val1, val2) << "\n";

  return 0;
}
```

Variables declared at function scope are only meaningful within the scope of that function, from the point of their declaration, until the end of the function block. Trying to access a function scope variable outside of the function it has been declared in will simply result in a 'variable not declared in this scope' error.

<br>

> ▶️ Create a program including the code shown in the example above. Make sure it compiles and runs as expected. 
> 
> Now try printing out the value of the variables `x`, `y`, `a` or `b` from within `main()`: what happens when you try to compile this program? 
>
> Now try setting the value of one of these variables from the global scope (i.e. outside of either `myfunction()` or `main()`. What happens when compiling this program?

<br>

This ensures that variables declared in one function cannot influence the execution of another function (unless they are passed to that function as arguments). This makes it much easier to reason about the operation of our programs, and eliminates the potential for a lot of errors. In fact, this forms the basis for a whole programming paradigm: [functional programming](https://en.wikipedia.org/wiki/Functional_programming)!

Once the function returns, all local variables are *destroyed*. Any memory associated with them is released and available for use in other parts of the program. The *lifetime* of function scope variables is therefore intimately tied to the body of the function they were declared in. This also bring distinct advantages, avoiding the need for us to manually manage when variables are created or destroyed. Relying on local variables for memory management also eliminates the scope for a whole other class of memory-related errors (we will see examples of manual memory management *much* later in the course).


## Block scope

In C++, variables can also be declared at *block scope*. This is very similar to function scope variables, which only exist within the scope of the function body: the *code block* containing the definition of the function. Block scope variables only exist within the scope of the particular *block* (compound statement where they were declared. This includes variables declared within for loops and other such constructs. 

For example:
```cpp
#include <iostream>
#include <cmath>

// debug mode is disabled by default:
bool debug_mode = false;

// This function computes the sum up to terms of some mathematical expression:
float eval_series (float a, float b, int nterms)
{
  float sum = 0.0;
  for (int n = 0; n < nterms; n++) {
    float numerator = std::abs (a - std::exp (n*b));
    float denominator = std::pow (b, n);
    sum += numerator / denominator;

    if (debug_mode)
      std::cout << "term " << n << ": " << numerator << " / " << denominator << "\n";
  }
  return sum;
}


int main ()
{
  // uncomment this line to enable debug mode:
  // debug_mode = true;

  float val = eval_series (0.34, 0.93, 5);
  std::cout << "Series evaluates to: " << val << "\n";

  return 0;
}
```
In the example above, the variables `a`, `b`, `nterms` and `sum` are all declared within the scope of `eval_series()` function. Within that function, the variables `n`, `numerator` and `denominator` are all declared within the code block for the `for` loop: they are therefore *block scope* variables. Any attempt at accessing them outside of that specific `for` loop will lead to errors such as 'no such variable declared within this scope'.

As for function scope variables, the *lifetime* of these variables is also tied to their scope. In the example above, the variables `n`, `numerator` and `denominator` will all be destroyed as soon as the `for` loop completes, and the memory associated with these variables will immediately be available for other uses.

In general, it is good practice to declare variables within the smallest enclosing scope, where possible. It is cleaner and easier to maintain: the variable is declared closer to the point of use, making it easier to check its type. It is also easier to verify the correct operation of the code, since we don't need to worry about whether the variable we used in one part of the code could influence some other part of the code.

## Variable shadowing

When looking up which variable value corresponds to which variable name, the compiler will always look at the narrowest scope first. This means that a variable declared at block scope will take precedence over a variable of the same name declared at function scope, and a variable at function scope will take precedence over a variable of the same name declared at global scope.  This is best illustrated with an example:
```cpp
#include <iostream>

int count = 0;   // <- global scope

void compute ()
{
  int count = 10;   // <- function scope
  for (int count = 0; count < 5; ++count) {    // <- block scope
    std::cout << "Inside the block, count = " << count << "\n";
  }
  std::cout << "\nInside the function, count = "<< count << "\n\n"; // <- function scope
}

int main()
{
  compute();
  std::cout << "Inside main(), count = " << count << "\n\n"; // <- global scope
  return 0;
}
```
As you can see, we have three declarations of the variable `count`. In theory, the code within the `for` loop should be able to use any of the global, function, or block scope variables &ndash; but our `count` variables all have the same name! Perhaps surprisingly, this is perfectly legal C++, and produces the following results on the terminal:
```
Inside the block, count = 0
Inside the block, count = 1
Inside the block, count = 2
Inside the block, count = 3
Inside the block, count = 4

Inside the function, count = 10

Inside main(), count = 0
```

What actually happens is that these three `count` variables do not actually refer to the same value or memory location: they are technically *different variables*, despite having the same name. When looking up which variable the current line of code is trying to access, the compiler assumes it's referring to the variable of that name within the closest enclosing scope. Within the `for` loop, the `count` variable refers to the block scope variable declared within the loop. There is no way for the code within the `for` loop to access the value of either `count` variables declared earlier at function and global scope. Within the function (but outside the `for` loop), the `count` variable used will be assumed to be the one declared at function scope &ndash; this is also the version that will be used for the final `std::cout` call. Finally, the `count` variable used in `main()` will the one declared at global scope, which hasn't been modified at all in the `compute()` function.

As you can see, declaring a function scope variable *hides* any variable of the same name that may have been declared at global scope. Likewise, declaring a block scope variable *hides* any variable of the same name that may have been declared at either function or global scope. This is called *variable shadowing*, and can lead to unexpected and subtle bugs.

Variable shadowing means the program is well-formed even if variables at different scopes use the same variable names. For example, this allows a function definition to remain unaffected if someone decides to add a global scope variable to the program at some later stage, even if it has the same name as one of the function's local variables.

<br>

> ▶️ Create a new program with the contents below, compile it, and run it. 
>
> ```cpp
> #include <iostream>
>
> int count = 0;   // <- global scope
>
> void compute ()
> {
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": count = " << count << "\n";
>
>   int count = 10;   // <- function scope
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": count = " << count << "\n";
> 
>   for (int count = 0; count < 20; ++count) {    // <- block scope
>     std::cout << "in " << __func__ << ", line " << __LINE__ << ": count = " << count << "\n";
>   }
>
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": count = " << count << "\n";
> }
>
> int main ()
> {
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": count = " << count << "\n";
>   compute();
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": count = " << count << "\n";
>
>   return 0;
> }
> ```
> Does the output make sense?

<br>

> [!NOTE]
> The above exercise makes use of the [`__func__`](https://www.geeksforgeeks.org/c/predefined-identifier-func-in-c/) and [`__LINE__` predefined macros](https://www.geeksforgeeks.org/c/predefined-macros-in-c-with-examples/).  These will be replaced by the name of the current function and line number respectively (this is performed by the [C preprocessor](https://www.geeksforgeeks.org/c/cc-preprocessors/)). The use of macros is considered outdated and is generally discouraged, but there are cases where they are useful, including for debugging as shown above!



# How arguments are passed to functions

To fully understand functions, we need to also understand how arguments are passed to functions. Perhaps surprinsingly, this is not as simple as it seems!

## Pass by value

Unless otherwise specified, any argument passed to a function is made available via so-called *pass by value* &ndash; also known as *pass by copy*. This means that the variable provided to the function is in fact a *copy* of the original argument. Here is an example to illustrate:

<br>

> ▶️ Create a C++ program with the following contents. Compile it, and run it.
> Are the results what you expected?
> ```cpp
> #include <iostream>
> 
> // we declare a simple function of one argument:
> void func (int x)
> {
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
>   x += 10;
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
> }
> 
> int main()
> {
>   int x = 0;
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
> 
>   func (x);
>   std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
> 
>   return 0;
> }
> ```

<br>

As you can see in the example above, modifying one of the arguments within a function does not modify its original value within the code that called the function &ndash; *when using pass by value*. The variable `x` declared in `main()` remains unmodified by the call the `func()`, even though we do modify `x` within that function! 

The reason for this is that the variable `x` passed to `func()` is a *copy* of the variable `x` declated in `main()`. Modifying the *local variable* `x` (a copy) within `func()` will make no difference to the original in `main()`. 

This would perhaps have been less confusing if we had chosen different names for the variables in `main()` and `func()`, for example:
```cpp
#include <iostream>

// we declare a simple function of one argument:
void func (int x)
{
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
  x += 10;
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
}

int main()
{
  int val = 0;
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": val = " << val << "\n";

  func (val);
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": val = " << val << "\n";

  return 0;
}
```
The fact that `val` remains unmodified by the call to `func()` is perhaps less surprising when written as above. However, as far as the compiler is concerned, these are identical pieces of code: the variable declared in `main()` was always distinct from the *copy* passed to `func()`.

The reason why variables are passed by value (by default) is primarily because this reduces the scope for errors. By default, a function cannot modify its arguments in unexpected ways. These kinds of guarantees make it much easier to verify that code will function as intended, which becomes increasingly important as the code grows in size and complexity.

However, it is also possible to provide arguments to a function using *pass by reference*. To understand this, we first need to explain what we mean by a *reference* in C++. 


## Introducing references

A [reference](https://www.geeksforgeeks.org/cpp/references-in-cpp/) acts as an *alias* for an existing variable. In effect, it allows us to provide a different way of *naming* or *accessing* an existing variable. 

A reference is declared in the same way as the original variable it references, but with the addition of an ampersand (`&`) immediately before the name of the reference. For example:
```cpp
double original = 10.0;
double& ref = original; // <- declares 'ref' to be a reference to the double 'original'

std::cout << "original = " << original << ", ref = " << ref << "\n";
```
would produce:
```
original = 10, ref = 10
```
as expected. 

Note that C++ references *must* be initialised when declared. The C++ standard mandates that a reference cannot be left empty or refer to a non-existant variable. Furthermore, once instantiated, a reference cannot be made to refer to a different variable: it will be alias for the variable it was set to refer to for the duration of its lifetime.

<br>

> ▶️ Write a simple C++ program, and copy the example above into its `main()` function. Compile and run it, and verify that it produces the expected output. 
>
> Now try to instantiate the reference without initialising it. For example:
> ```cpp
> double original = 10.0;
> double& ref;
> ref = original;
> 
> std::cout << "original = " << original << ", ref = " << ref << "\n";
> ```
> How does the compiler handle this case?

<br>

Importantly, any operation performed on `ref` will also affect `original`, and vice-versa.

<br>

> ▶️ Modify your previous C++ program by adding some value (say `3.1`) to `original` after the variables have been declared, but before the call to `std::cout`. Is the output as you'd expect? 
>
> Now try adding some other value to `ref` instead. Does this also work as you'd expect?

<br>


## Pass by reference

The reason C++ references are useful is that they allow us to operate on an
existing variable without necessarily knowing its name. We can provide a reference to an existing variable as an argument to a function, and the function can operate on that reference, which will give it direct access to the original. 

As a simple analogy, consider some legal document that a lawyer may need to produce routinely. The document is always the same (maybe it's the deeds to a house, or a prenuptial agreement), the only change is the name of the people involved, and maybe some other details (such as the address of the house).  These documents typically refer to 'the applicant' or some other suitable generic placeholder throughout the document, and only require the lawyer to fill out who 'the applicant' actually is *once* at the start of the document.  We can think of the actual applicant as the original variable that we provide as an argument, the placeholder 'the applicant' as a reference to the actual applicant, and the legal document as our function, which can now be written very generically as applying to 'the applicant', without needing any further modification when applying to a different actual applicant. 

This is what this might look like for the previous example:
```cpp
#include <iostream>

// we declare a simple function of one argument:
void func (int& x)   // <- NOTE: the function now expects a *reference* to an int!
{
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
  x += 10;
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": x = " << x << "\n";
}

int main()
{
  int val = 0;
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": val = " << val << "\n";

  func (val);
  std::cout << "in " << __func__ << ", line " << __LINE__ << ": val = " << val << "\n";

  return 0;
}
```
In the above, note that the only change we made is the addition of a single `&` character in the declaration of our `func()` function. It's a subtle change, but this makes all the difference!

<br>

> ▶️ Modify the code you had previously written for this example to use a *reference* rather than a copy, as shown above. Compile and run it. How does the output differ from the last time you ran it? Can you understand why this single `&` character makes a difference?

<br>


As you can see from the exercise above, any operation performed on the reference within the function will also affect the original, in contrast to what happens when passing the argument by value. This is sometimes useful in cases where we wish to provide multiple outputs from our function, as we can only return a single value. 

The following example uses [the Babylonian method](https://www.cantorsparadise.com/a-modern-look-at-square-roots-in-the-babylonian-way-ccd48a5e8716) to compute the square root of a real positive number *s*, using the following iterative strategy:

$$ x_{n+1} = \frac{1}{2}\left(x_n + \frac{s}{x_n} \right) $$

which we can repeat until convergence to a specified tolerance *ε* (set to 10<sup>-12</sup> in this example):

$$ \left| x_{n+1} - x_n \right| \leq \epsilon $$

However, in this case, we want to know not just the answer, but also how many iterations were required to get to the answer.  We can do this by using the regular return value to provide the computed square root of the argument, and for the number of iterations, passing an integer *by reference* that will be updated within the function. Providing this integer *by reference* is crucial here, since this is what allows the function to modify the original variable, so that we can access the correct value in the context of the invoking code:

```cpp
#include <iostream>
#include <cmath>

// This function computes the square root using the Babylonian method:
double babylonian_sqrt (const double value, int& niter)
{
  double x_current = value;   // <- the current estimate
  double x_prev = 0.0;        // <- the previous estimate

  niter = 0;
  while (std::abs (x_current-x_prev) > 1e-12) {
    x_prev = x_current;
    x_current = 0.5 * (x_prev + value/x_prev);
    niter++;
  }

  return x_current;
}


int main ()
{
  std::cout << "Enter a number: ";
  double x;
  std::cin >> x;

  int n;   // <- note we need to provide an integer to store the number of iterations!
  double val = babylonian_sqrt (x, n);
  std::cout << "Series evaluates to: " << val << " in " << n << " iterations\n";

  return 0;
}
```
<br>

> ▶️ Have a go at compiling the code above, and spend some time to make sure you understand what is going on!

<br>

> ▶️ Create a C++ program to meet the following requirements:
> - write a function to prompt and read in 3 floating-point values from the user, representing the lengths of the 3 sides of a triangle.
> - write a function to compute the area of a triangle using [Heron's formula](https://en.wikipedia.org/wiki/Heron%27s_formula):
>
> $$ 
> A = \sqrt{ s (s-a)(s-b)(s-c) } \textrm{      where      } s = \frac{1}{2}(a+b+c) 
> $$
>
> - write a `main()` that makes use of both functions to request these 3 values from the user and print the area of the corresponding triangle
> 
> *[🔍 check your answer](../blob/2A_answers/examples/2A/pass_by_reference/main.cpp)*

As you can see, passing an argument by reference provides a way for the function to modify the original argument, and effectively allows a function to return multiple values. However, note that **this is not the best way** to return multiple return values: we will see better ways to deal with this later in the course.

> [!WARNING]
> Declaring a function as taking an argument by reference clearly signals to any *user* of the function that the argument *could* be modified when calling this function. You should not use (non-`const`) pass by reference if there is no genuine need to modify the original variable!
>
> While there are some legitimate reasons for functions to take one or more arguments by reference, this is *not generally recommended*: there are often better ways to achieve what you need. 
>
> One clear disadvantage of the pass by reference approach is that it is not obvious when looking at the point where the function is called that one of its arguments may be modified. In the example above, looking at the line where the `babylonian_sqrt()` function is invoked:
> ```cpp
>   double val = babylonian_sqrt (x, n);
> ```
> you cannot tell simply by looking at this line that its second argument `n` might be modified. To know this, you would need to refer to the function declaration, and/or any associated documentation for that function (if any).  This can lead to unexpected surprises (and bugs!) when users of your function aren't aware of this. Bear in mind that users of your function include *you*: it is remarkably easy to forget such details when coming back to your own code weeks or months later...



## Pass by const reference

There is however one very good use case for passing by reference: when we need to provide an argument that could be computationally expensive to copy (for example, a large vector of values). In this case, the motivation is not to allow the function to modify the original value of its argument, but to avoid the cost of needlessly creating (and destroying) a copy. In such cases, it is very common to pass by const-reference, which looks something like this:
```cpp
double compute_mean (const BigVectorType& values);
```
We will see what kind of variable `BigVectorType` might represent in the next session. But for now, we can simply assume that it is a variable that might hold a lot of data, and would consequently be expensive to copy when passed by value. In this example, the function needs to compute the mean: it should only need read-only access to the original values, and should not be modifying them in any way.  We can instead pass by const-reference: this passes an *alias* for the original variable to the function, but with a compiler-enforced guarantee that it cannot be used to *modify* the original `values` variable, it can only be used to *query* its contents. 

This can have considerable advantages in terms of performance and memory usage, avoiding the need for a full copy of the data vector to be created, only for it to be destroyed again once the mean has been computed. 

We will come back to this topic in the next session.


# Function overloading

Function overloading is a C++ feature, which refers to the declaration of multiple functions with the same name, but with *different arguments*. For example, we can define a function to return the largest of its argument:
```cpp
int max_of (int a, int b)
{
  if (a>b) return a;
  else return b;
}
```
which we can use in our code like this:
```cpp
int x, y;
...
int m = max_of (x,y);
```
This is useful, but what if we have variables of a different type, such as `float`? We can also define an equivalent function to do the same thing for `float` variables, and give it the *same name* thanks to operator overloading:
```cpp
float max_of (float a, float b)
{
  if (a>b) return a;
  else return b;
}
```

The compiler knows which version to use by looking at the arguments at the point of use. In this case, it looks at the argument *type*, and uses the most appropriate matching version. For example:

```cpp
int x, y;
float a, b;
...
int m = max_of (x,y);      // <- uses max_of(int,int)
float v = max_of (a,b);    // <- uses max_of(float,float)
```
In a very real sense, the argument list (including their types) becomes part of the function name, and is involved in the process of [name resolution](https://en.wikipedia.org/wiki/Name_resolution_%28programming_languages%29).

We could also define overloads for other types, such as `double`, `char`, etc.  But we can also change the *number* of arguments. We could define a `max_of()` function of *three* arguments, with the same objective: return the maximum value in the argument list:
```cpp
int max_of (int a, int b, int c)
{
  if (a>b) {
    if (a>c) return a;
    else return c;
  } 
  else {
    if (b>c) return b;
    else return c;
  }
}
```
which we could use as expected:
```cpp
int x, y, z;
...
int m_xy = max_of (x,y);
int m_3d = max_of (x,y,z);
```
This time, the compiler can infer which version to use based on the number of arguments: as long as it can find a version of this function that matches the number *and* type of the arguments provided, there is no problem.  We could of course define an equivalent version of three `float` arguments, etc.

Function overloading is helpful in that it allows us to re-use the same function name for operations that are conceptually similar, only differing in the type or number of arguments, as was the case with our `max_of()` function.  This helps to improve the readability of our code by avoiding having to define differently-named functions for these different cases. To illustrate, without function overloading, we would need to define functions such as:
```cpp
int max_of_int2 (int x, int y);
int max_of_int3 (int x, int y, int z);
...
float max_of_float2 (float x, float y);
float max_of_float3 (float x, float y, float z);
...
```
and we would then need to make sure to use the correct one in the appropriate context, which needlessly complicates and obscures the intent of the code at the point of use. With function overloading, we can write much cleaner and more expressive code that focuses on what we want the code to do, rather than worrying about exactly which types are being used at which point.

<br>

> ▶️ Write a function `log_one_plus_x()` to approximate the value of *ln*(1+*x*) using its Maclaurin series:
>
> $$ \ln(1+x) = \sum_{n=1}^\infty \frac{(-1)^{n+1} x^n}{n} \approx x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} +  \cdots $$
>
> Your function should compute the value up to the first 10 elements in the series. Add a `main()` function making use of your program to verify that it provides the expected value for small values of *x* (for example, *ln*(1+0.1) = 0.0953101798). 
> 
> Now add another function, overloading the first one by adding a second argument to specify the number of elements to include in the series, allowing the user to control the level of precision. Verify that your function works as expected using different numbers of elements. 
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/function_overloading/main.cpp)*

<br>

> [!WARNING]
> One issue to look out for when using overloading a function is to ensure there is no ambiguity in which version to use in which context. Sometimes, the compiler cannot tell whether one version is 'better' than another based on the arguments alone. For example, there may not be an exact match, but there may several versions where the arguments can implicitly be type-converted to match. For example, what happens if we call our `max_of()` function with an `int` and a `float` as arguments? Should it call the `int` version, or the `float` version? In such cases, the compiler will typically raise an error about *ambiguous overload resolution*.

<br>

> [!NOTE]
> We cannot overload a function based on its return type alone. Only the argument list can be considered when overloading.  


# Default arguments

Another useful C++ feature is the ability to specify *default arguments*. This allows us to declare functions taking multiple arguments, and also provide values that some of these arguments will take *unless specified*. For example, we could define a function to compute the value for the [Normal distribution](https://en.wikipedia.org/wiki/Normal_distribution), which has the following equation:

$$ f(x) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}} $$

where *x* is the value at which we want to evaluate the Normal distribution, *μ* is the mean of the distribution, and *σ* is its standard deviation. 

```cpp
#include <iostream>
#include <cmath>

const double pi = 3.141592653589793238462643;

double norm_dist (double x, double mean, double standard_dev)
{
  double norm = 1.0/std::sqrt(2*pi*standard_dev*standard_dev);
  return norm * std::exp (- (x - mean)*(x-mean) / (2.0*standard_dev*standard_dev));
}

int main ()
{
  const double x = 1.0;
  std::cout << "N(x) = " << norm_dist (x, 0.0, 1.0) << " at x = " << x << "\n";

  return 0;
}
```
However, very often we will only be concerned about *σ* = 1 case. It would be nice not to have to specify it every time. This is where we can use a *default argument*:
```cpp
...
double norm_dist (double x, double mean, double standard_dev = 1.0)
...
```
Note that we have added the `= 1.0` to the `standard_dev` argument. If we now invoke our function *without specifying the standard deviation*, the default value will be used instead:
```cpp
...
  std::cout << "N(x) = " << norm_dist (x, 0.0) << " at x = " << x << "\n";
...
```

> [!NOTE]
> in C++, default values can only be provided for the last argument(s). This makes sense as it would not be possible to *omit* an earlier argument without also omitting the later ones!

This isn't limited to a single argument. We can specify default values for as many arguments as we wish &ndash; provided they appear at the *end* of the argument list. For example, most often we are only concerned with the *μ* = 0 case. Since we've already provided a default value for `standard_dev` (the last argument), we can also provide one for `mean` (the second to last argument):
```cpp
...
double norm_dist (double x, double mean = 0.0, double standard_dev = 1.0)
...
```
and we can now invoke our function as:
```cpp
...
  std::cout << "N(x) = " << norm_dist (x) << " at x = " << x << "\n";
...
```
This allows us to keep our code simple for the default case, and only provide values for these arguments when we need to use non-default values. 

<br>

> ▶️ Modify the code you wrote earlier to compute *ln*(1+*x*), to define a single `log_one_plus_x()` function, and relying on a *default argument* to achieve the same outcome. You should be able to achieve this without modifying the code in your `main()` function. 
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/default_arguments/main.cpp)*

<br>

It is not always obvious *when* to use default arguments. As a general rule, you should only use default arguments where it makes sense for it to be the default: maybe it's the value conventionally used, or it's an adjustable parameter best left at its default value unless there is a clear rationale for adjusting it. This will depend on the specifics of the situation, but a good rule of thumb is that someone reading your code should not be left wondering whether the value used was sensible!

> [!NOTE]
> Default values can only be specified in the function *declaration*. This means that if you are defining your functions separately from its declaration, you should not specify the default values again with the definition. The compiler expects default values to be provided once at the point the function is declared.


# The call stack

To gain a deeper understanding of functions, it helps to get to grips with the [call stack](https://en.wikipedia.org/wiki/Call_stack). When a function is called or invoked, some memory is immediately created to hold its arguments and any local variables it will be using. This memory is held in a special location in the program's memory space called the *call stack*.

In programming, the word [stack](https://www.geeksforgeeks.org/dsa/stack-data-structure/) is used to refer to a type of data structure that allows bits of information to be *stacked* on top of each other, and provides operations that allow new entries to be *pushed* onto the top of stack, or allow existing entries at the top of the stack to be *popped* off the top and discarded. You can think of it as a stack of plates, waiting to be washed up: the waiters will bring dirty plates from the dining room and *push* them on top of the existing stack of plates, and the washers will *pop* each plate off the top of the stack to clean them.  This type of data structure is also referred to as a 'last in, first out' (or less commonly, 'first in, last out').

This closely mirrors how the call stack works: each function is allocated a corresponding *stack frame*, with enough memory to hold its arguments and local variables (including the return value), and these stack frames are pushed onto the call stack when a function is invoked, and popped when the function returns. 

Consider the previous example:
```cpp
#include <iostream>
#include <cmath>

const double pi = 3.141592653589793238462643;

double norm_dist (double x, double mean, double standard_dev)
{
  double norm = 1.0/std::sqrt(2*pi*standard_dev*standard_dev);
  return norm * std::exp (- (x - mean)*(x-mean) / (2.0*standard_dev*standard_dev));
}

int main ()
{
  const double x = 1.0;
  double value = norm_dist (x, 0.0, 1.0);
  std::cout << "N(x) = " << value << " at x = " << x << "\n";

  return 0;
}
```

When the program starts, a new stack frame is created for the `main()` function, and is pushed onto the call stack:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = ? | ? |

Within `main()`, the function `norm_dist()` is invoked. This creates a new stack frame for it to hold its arguments and local variables, and pushes it onto the stack (note that in the illustration below, the stack grows *down*):

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = ? | ? |
| `norm_dist()` |  `x` = 1, `mean` = 0, `standard_dev` = 1 | `norm` = ? | ? |

Within `norm_dist()`, the `std::sqrt()` function is invoked. Again, this pushes a new stack frame for it onto the stack, to hold its arguments and any local variables required for the computation:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = ? | ? |
| `norm_dist()` |  `x` = 1, `mean` = 0, `standard_dev` = 1 | `norm` = ? | ? |
| `std::sqrt()` |  `num` = 6.283185 | (unknown) | ? |

When `std::sqrt()` is about to return, its return value is placed in a known location within its stack frame, ready to be copied back into the previous function's stack frame in the call stack:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = ? | ? |
| `norm_dist()` |  `x` = 1, `mean` = 0, `standard_dev` = 1 | `norm` = ? | ? |
| `std::sqrt()` |  `num` = 6.283185 | (unknown) | 2.50663 |

The stack frame for `std::sqrt()` is then *popped*, and execution resumes within the previous function in the call stack, `norm_dist()`:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = ? | ? |
| `norm_dist()` |  `x` = 1, `mean` = 0, `standard_dev` = 1 | `norm` = 2.50663 | ? |

Within `norm_dist()`, the `std::exp()` function is also invoked, which involves similar steps: a stack frame for `std::exp()` is pushed onto the call stack, the function executes, the return value is written back at the correct location in the calling stack frame, and the stack frame for `std::exp()` is then popped and discarded..

When `norm_dist()` returns, its return value is placed in a known location within its stack frame, ready to be copied back into the stack frame of the function that called it:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = ? | ? |
| `norm_dist()` |  `x` = 1, `mean` = 0, `standard_dev` = 1 | `norm` = 2.50663 | 0.241971 |

The stack frame for `norm_dist()` is then *popped*, and execution resumes within the previous function in the call stack, `main()`:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = 0.241971 | ? |

Within `main()`, the value is printed to the terminal, and eventually the final `return` statement is reached, and the return value for `main()` is set within its stack frame:

| function | arguments | local variables | return value |
|:----:|:---:|:---:|:---:|
| `main()` |  | `x` = 1, `value` = 0.241971 | 0 |

Finally, `main()` itself is popped off the call stack, and the program exits.

An important message to take home from this is that every function *call* gets *its own independent stack frame*, complete with its own version of its arguments, local variables, etc.  This allows for more intricate features, such as *recursive functions*, as described below.


## Recursive functions

The fact that every function *call* gets its own stack frame, *even if it's calling the same function*, makes it possible to write [recursive functions](https://www.geeksforgeeks.org/dsa/introduction-to-recursion-2/): a function can invoke *itself* as part of its own code. To illustrate this, let's look at a very simple example: the sum of the first $n$ numbers:

$$ s_n = \sum_{n=1}^n n $$

We can implement this using recursion by noting that this can also be written as a recursive formula:

$$ 
s_n = \begin{cases} 
  s_{n-1} & \text{if } n > 1 \\ 
  n & \text{ otherwise} 
\end{cases} 
$$

This means we can write this as a recursive function:
```cpp
int sum_up_to (int n)
{
  if (n > 1)
    return n+sum_up_to (n-1);
  else
    return n;
}
```

> [!TIP]
> This is in fact a good candidate for the [ternary
> operator]((1B)-Variables,-data-types,-and-control-flow#the-ternary-operator):
> ```cpp
> int sum_up_to (int n) { return n > 1 : n+sum_up_to (n-1) : n; }
> ```

We can use this function in our code like this:
```cpp
int main() 
{
  std::cout << "Sum up to 10 = " << sum_up_to (10) << "\n";
  return 0;
}
```

To understand how this works, let's consider the case for *n* = 3, and walk through the execution of the code, keeping track of the *call stack*:

| step | stack frame 1  | stack frame 2  | stack frame 3 | stack frame 4 |
|:----:|:-:|:-:|:-:|:-:| 
| 1    | `main()`<br><br>**⇒ call `sum_up_to(3)`**<br>*return value* = ? | | | | 
| 2    | `main()`<br><br><br>*return value* = ? | `sum_up_to(3)`<br>*n* = 3<br>**⇒ call `sum_up_to(2)`**<br>*return value* = ? | | | 
| 3    | `main()`<br><br><br>*return value* = ? | `sum_up_to(3)`<br>*n* = 3<br><br>*return value* = ? | `sum_up_to(2)`<br>*n* = 2<br>**⇒ call `sum_up_to(1)`**<br>*return value* = ? | | 
| 4    | `main()`<br><br><br>*return value* = ? | `sum_up_to(3)`<br>*n* = 3<br><br>*return value* = ? | `sum_up_to(2)`<br>*n* = 2<br><br>*return value* = ? | `sum_up_to(1)`<br>*n* = 1<br>**⇒ return *n***<br>*return value* = 1 | 
| 5    | `main()`<br><br><br>*return value* = ? | `sum_up_to(3)`<br>*n* = 3<br><br>*return value* = ? | `sum_up_to(2)`<br>*n* = 2<br>**⇒ return *n* + *result***<br>*return value* = 3 | | 
| 6    | `main()`<br><br><br>*return value* = ? | `sum_up_to(3)`<br>*n* = 3<br>**⇒ return *n* + *result***<br>*return value* = 6 | | | 
| 7    | `main()`<br><br>**⇒ print result: 6**<br>*return value* = 0 | | | | 

Take your time to understand how this work, and appreciate that this is only possible because each distinct *call* to `sum_up_to()` has its own distinct stack frame, and hence its own version of its argument *n*, which it keeps track of separately from all of the other calls to `sum_up_to()`. 

You will also note that there are a few requirements for recursion to work:
- We need to identify the condition where the solution is known *without further recursion* (the *base case*). In our example, this is when *n* ≤ 1.
- We need to identify when the answer requires a recursive call (the *recursive case*). In our example, this is when *n* > 1.
- We need to make sure the recursion terminates once the base case has been reached. For this to work, we need to make sure the base case *will* be reached, otherwise we risk entering an infinite recursion, which will crash our program.

<br>

> ▶️ Write a C++ program with a recursive function to compute the factorial of a number *n*:
>
> $$ n! = n \times (n-1) \times (n-2) \times \cdots \times 1 $$
>
> Use this function within `main()` to prompt the user for a number and display its factorial on the terminal.
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/factorial_using_recursion/main.cpp)*

<br>

> ▶️ Write a recursive function to compute and display the Fibonacci sequence, which consists of a series of numbers where each number is the sum of the two preceeding ones, with the first two numbers set to 0 & 1:
>
> $$ F(n) = \begin{cases} 
>   F(n-1) + F(n-2) & \text{if } n > 1 \\
>   n & \text{otherwise}
> \end{cases}
> $$
>
> Use this function within `main()` to prompt the user for the number of elements to display, and print out the corresponding sequence on the terminal.
>
> *[🔍 check your answer](../blob/2A_answers/examples/2A/fibonacci_using_recursion/main.cpp)*

<br>

> [!WARNING]
> While recursion is an interesting way to solve many problems, it is rarely the most efficient. Tnis is because every function call involves allocating a full stack frame, which is larger than just the arguments and local variables, since the system needs to keep track of other program state. It also takes time to set up the new stack frame and call the function. This reduces performance in terms of both execution speed and memory usage. For deep recursion cases, we also run the risk of a [stack overflow](https://en.wikipedia.org/wiki/Stack_overflow) error, since the amount of space available to store the stack frames is limited.
>
> For these reasons, it is typically best to *avoid* recursive solutions unless there are clear advantages over simpler iterative solutions.

<br>

> ▶️ Modify the code you wrote to compute the factorial of the number *n* so that it works *without recursion*.
> 
> *[🔍 check your answer](../blob/2A_answers/examples/2A/factorial_without_recursion/main.cpp)*

<br>

> ▶️ Modify the code you wrote to compute the Fibonacci sequence so that it works *without recursion*.
> 
> *[🔍 check your answer](../blob/2A_answers/examples/2A/fibonacci_without_recursion/main.cpp)*

<br>

