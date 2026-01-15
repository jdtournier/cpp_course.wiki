# Variables and data types

In all programming languages, information is stored in *variables*, which are
data items of some type that have been given a name. For instance, we could
have an *integer* variable named `some_integer`, set to the value 12. 

What this means is that the information corresponding to our variable is stored
somewhere in the *memory* of our computer. It will be stored in binary (using
ones & zeros), encoded according to its *data type*. For example, an integer
will typically take up 32 bits, stored using [two's
complement](https://en.wikipedia.org/wiki/Two%27s_complement) representation.

Note that while we can talk in term of *bits*, it is common to talk in units of
8-bit chunks, called *bytes*. Our 32-bit integer therefore takes up 4 bytes. 

## Data types

C++ is a [*statically-typed*
language](https://www.geeksforgeeks.org/type-systemsdynamic-typing-static-typing-duck-typing/).
This means that every variable needs to have its type defined before use. Once
defined, a variable cannot change its type.  The compiler will check the
validity of operations at *compile time*. 

This contrasts with *dynamically-typed* languages, where the validity of
operations is determined at *run-time*, based on the type of the variables at
that point in time. 

In general, static typing is more computationally efficient, but more
importantly leads to fewer run-time errors, many of which are due to passing
variables of an unexpected type to a part of the code that doesn't know how to
handle information of that type.

Let's go over the basic types available in C++.

| type name | description | bits | range |
|:----:|:-----:|:---:|:----:|
| `bool` | true/false | ? | `true` or `false` |
| `char` | integer | 8 | -127 to 128 |
| `unsigned char` | integer | 8 | 0 to 256 |
| `short int` | integer | 16 | -32768 to 32767 |
| `short unsigned int` | integer | 16 | 0 to 65535 |
| `int` | integer | 32 | &pm;2.15&times;10<sup>9</sup> |
| `unsigned int` | integer | 32 | 0 to 4294967295 |
| `long int` | integer | 64 | &pm;9.22&times;10<sup>18</sup> |
| `long unsigned int` | integer | 64 | 0 to 1.85&times;10<sup>19</sup> |
| `float` | floating-point | 32 |  &pm;3.4<sup>-38</sup> to &pm;3.4<sup>38</sup> |
| `double` | floating-point | 64 |  &pm;1.7<sup>-308</sup> to &pm;1.7<sup>308</sup> |

Note that the C/C++ standard does not mandate how many bits each type should be!
- an `int` may actually be 16 bits on a small embedded system
- a `long int` may not be 64 bits on all platforms

In the above, integer types (including `char`, `short int`, `int` and `long
int`), are *signed* by default. This means that they can take on negative
values. This is done by reserving one bit to store the *sign* of the value
(though it's not quite a simple as this, since this is actually achieved using
[two's complement](https://en.wikipedia.org/wiki/Two%27s_complement)). If we
know our variable will never store negative values, and we want to be able to use
the full range of positive values, we can declare *unsigned* versions of these
variables. 

## Declaring variables

In C++ (and C), a variable is declared by stating the type, followed by the
name of the variable, and optionally an assignment. This is finished with a
semicolon, to mark the end of the statement. 

For example, this defines an integer called `x`:
```cpp
int x;
```
<br>

> ▶️ Open your `hello_world` program from the last session, and modify it to
> declare some variables, and print them on the terminal. For example:
> ```cpp
> #include <iostream>
> 
> int main()
> {
>   int x;
>   std::cout << "x = " << x << "\n";
>   return 0;
> }
> ```
> Compile and run the program, [as shown in the last session](Worksheet-01A#compiling-the-code).

> [!NOTE]
> In the above, note that we are using the *insertion operator* (`<<`) multiple
> times in the same statement. This allows us to produce more complex output as
> required. In this case, we can printing the text `x = `, followed by the
> value contained in the variable `x`, followed by a newline. The compiler can
> tell that we need to print a variable of type `int`, and will therefore
> perform the necessary conversion from the 32-bit binary representation for an
> `int` to its human-readable text equivalent. 
>

<br>

> ▶️ Try running the program multiple times. Does the value of `x` remain the
> same every time? 

> [!NOTE]
> In the example above, it is possible that the value of `x` remains zero no
> matter how many times you run it. This is because we have essentially started
> with a clean slate: the program has not used any memory so far, and all its
> memory has been set to zero when it started. This can give you a false sense
> of security. In general, uninitialised declarations at a later stage in the
> program may very well lead to semi-random values for such variables, as the
> program starts to re-use some of the memory that earlier parts of the code
> were using. 

<br> 

In the previous example, the variable is left *uninitialised*: its value is
undefined, and could be different every time the program is run. 

> [!CAUTION]
> Using undefined variables is a major source of errors and bugs. Be very
> careful with uninitialised variables! If in doubt, always initialise your
> variables with the value you were actually expecting (which will often be
> zero).

<br>

> ▶️ Try modifying your program to assign a specific value to your variable.
> Compile and run your program to verify that the variable has indeed been set
> to that value.

<br>

The previous example declared an `int`, but there are many other types. For
example, this defines a floating-point value called `weight`, and initialises
it to the value 71.23:
```cpp
float weight = 71.23;
```

> ▶️ Try modifying your program to declare and print a variable of different type. 
> Compile and run your program to verify that the variable has indeed been set
> to that value.

<br>

> ▶️ Try modifying your program to declare a variable of type `int`, but assign
> a floating-point value to it (e.g. 29.734 or -3.95).
> Compile and run your program: what value was the variable actually set to?

<br>

> ▶️ Try modifying your program to declare a variable of type `unsigned int`,
> but assign a negative value to it (e.g. -2).
> Compile and run your program: what value was the variable actually set to?

<br>

> ▶️ Try modifying your program to declare a variable of type `short int`, but
> assign a larger value to it than can be repesented using 16 bits (e.g.
> 40000).  Compile and run your program: what value was the variable actually
> set to?

<br>

## Making sense of compiler errors

Consider the code snippet below. There are some bugs (errors) in the code below, some of which you may be able to spot simply by looking at the code. But let's use the opportunity to practice inspecting compiler errors.

```cpp
#include <iostream>

int main ()
{
    int a;
    floaty;
    int z;
    long int p = 1000;
    const max = 100;
    const float e;
    char c
    short z;

    return 0;
}
```

<br>

> ▶️ Try to compile this program without modifying it. Can you understand the
> output of the compiler?

If you tried to compile the code above, you should have seen quite a few errors
appear on the terminal. Compiler errors can be really daunting, especially when
they run over several pages &ndash; but they are very informative once you get
used to them.

When trying to fix compiler errors, it's always best to **scroll up to the very
first error**: in many cases, subsequent errors are due to knock-on effects of the
first error, and fixing that one often fixes many others at the same time.
Looking at the example above, the first error shown should be similar to this:
```
main.cpp: In function ‘int main()’:
main.cpp:6:5: error: ‘floaty’ was not declared in this scope; did you mean ‘float’?
    6 |     floaty;
      |     ^~~~~~
      |     float
...
```
There is a lot of information shown, but this is what to look out for:
- **The *file* and *line number* where the error was found:**
  ```
  main.cpp:6:
  ```
  If you go straight there and take a closer look, you'll often figure out the
  issue without even having to decipher the main error message.
- **A description of the error:**
  ```
  error: ‘floaty’ was not declared in this scope; did you mean ‘float’?
  ```
  This can often seem very cryptic as a good error message relies on
  understanding what you had *intended* to do, and the compiler is not very good
  at figuring this out...  But the compiler is rarely wrong about the nature of
  the error!
- **Preview of the affected line, showing the exact location of the error:**<br>
  ```
     6 |     floaty;
       |     ^~~~~~
       |     float
  ```
  Here, the compiler pinpoints the exact part of the line where it found the
  issue. This can be useful when you have a long and complicated line of code,
  and knowing the exact location is often really helpful to figure out the issue.

Take time to inspect the compiler's error messages: you will see a *lot* of
them, and it really is worthwhile spending some time to familiarise yourself
with them!

### The `auto` keyword

When declaring a variable, there is often enough context for the compiler to work out what the type must be. In such cases, we can use the keyword `auto` instead of the actual type, which instructs the compiler to use whichever type it can deduce, typically by inspecting the type of the value that is being assigned to our variable when it is declared.

For example:
```cpp
auto i = 3;           // <- int (default)
auto d = 45.4;        // <- double (default floating-point type)
```
In the example above, the variables are being assigned values from [literals](https://www.geeksforgeeks.org/cpp/cpp-literals/), whose type is deduced by the compiler as a `double` if there is a decimal point, or `int` otherwise. 

There are other ways to specify literals if slightly different types are required (refer to the previous link for details). The main ones to know about are the `u` suffix to modify the `int` to its `unsigned` variant, and the `f` prefix to modify the `double` to its single-precision `float` variant (lower case or upper case are considered equivalent):  

```cpp
auto u = 34U;         // <- unsigned int
auto f = -34.23f;     // <- float 
```
While is makes little sense to use the `auto` keyword for simple variable declarations, they can be very convenient when variables are declared as the return value of a function (we'll describe this when we cover [functions]((2A)-Functions#the-auto-keyword)).


## Arithmetic operators

C++ (and C, and many other languages!) provide standard *operators* to perform
most mathematical and logical operations we would expect. These include:

- [Arithmetic
  operators](https://www.geeksforgeeks.org/cpp/cpp-arithmetic-operators/): `+`, `-`, `*`, `/`, `%`
  - the latter is the [modulo (remainder)
    operator](https://www.geeksforgeeks.org/cpp/modulo-operator-in-c-cpp-with-examples/)
- [Assignment
  operators](https://www.geeksforgeeks.org/cpp/cpp-assignment-operators/): `=`, `+=`, `-=`, `*=`, `/=`
  - Other than the first one, these actually combine an arithmetic operator
    with an assignment
  - for example, `a += 5;` is equivalent to `a = a + 5;`
    - always use the combined operator if appropriate
- [Increment/decrement
  operators](https://www.geeksforgeeks.org/cpp/cpp-increment-and-decrement-operators/): `++x`, `x++`, `--x`, `x--`
  - for example, `x++;` is equivalent to `x += 1;` or `x = x + 1;`
  - the difference between `++x` and `x++` is the *return value*
    - `x++` returns the original value of `x`, while `++x` returns the updated value of `x`
    - this only matters when the return value is used, for example:<br>
      ```
      int x = 5;
      std::cout << ++x << "\n";     // x is now 6, and the value printed will also be 6
      std::cout << x++ << "\n";     // x is now 7, but the value printed will still be 6!
      ```
- [Comparison
  operators](https://www.geeksforgeeks.org/cpp/cpp-comparison-operators/): `==`, `!=`, `<`, `>`, `<=`, `>=`
  - these return a `bool` (true / false)

Some operations only work for certain types.
- e.g. you can add an `int` and a `double`
- you can't use the modulo operator on a `float` or `double`

<br>

> ▶️ Modify your program to experiment with these operators. Declare several
> variables and use them in expressions within your program, for example:
>
> ```cpp
> #include <iostream>
> 
> int main()
> {
>   int x = 12, y = 23;
>   int result = x+y;
>   std::cout << "x = " << x << ", y = " << y << ", x+y = " << result << "\n";
>   return 0;
> }
> ```

<br>

> ▶️ Try using these expressions *inline* within other statements, for example
> directly within the `std::cout` statement:
>
> ```cpp
> #include <iostream>
> 
> int main()
> {
>   int x = 12, y = 23;
>   std::cout << "x = " << x << ", y = " << y << ", 2*(x+y) = " << 2*(x+y) << "\n";
>   return 0;
> }
> ```

<br>


### Operator precedence

- First: increment, decrement
- Second: multiply, divide, modulo
- Third: addition, subtraction

<br>

> ▶️ According to these rules, what is the output of `6 +  3 * 4 / 2 + 2` ?
> Modify your program to verify your answer.

Don't hesitate to use brackets to clarify!

<br>

> ▶️ Look at the code below. What do you expect this to produce?
> Modify your program to verify your answer.
>
> ```cpp
> int x = 5, y = 12;
> std::cout << y - x++ / 3 * --y << "\n";
> ```

<br>


## Implicit type conversion

[Implicit type
conversions](https://www.geeksforgeeks.org/type-conversion-in-c/) occurs when
mixing data types in an operation, and can have unexpected effects. As examples
of implicit type conversion:
- you can add a `bool` and a `char`, but they will first be converted to
  integer values (`true`=1, `false`=0 for `bool`,
  [ASCII](https://en.wikipedia.org/wiki/ASCII) values for `char`)
- you can add an `int` and a `float`, but the `int` will first be converted to a `float`

The exact [rules for type
conversion](https://en.cppreference.com/w/c/language/conversion) are fairly
complex, but the general principle is that the compiler will use the type with
greatest range and/or precision.

<br>

> ▶️ Modify your code declare variables of different types, and perform
> operations on them to see how the compiler handles this. For example:
>
> ```cpp
> int x = 12;
> float y = 1.34;
> std::cout << x+y << endl;
> ```
>
> Try other operators, and different types for `x` & `y`.

<br>

## Integer vs. Floating-point arithmetic

Be careful with performing integer arithmetic, as the result can be different
to floating point arithmetic! 

For example: 
- `1 / 3` evaluates to `0`: two integer inputs will force an integer output.
- but `1.0 / 3` evaluates to `0.33`: the `int` 3 will be implicitly converted
  to `float` thanks to the rules above.

This can leads to problems especially when computing values from hard-coded
constants, since the compiler will represent a value written as an integer as
an `int` by default. 

<br>

> ▶️ Modify your code to perform the following assignment, then print out the
> value of `f`:
> ```cpp
> float f = 2/5;
> ```
>
> Modify your code to make sure `f` is given the expected value of 0.4,
> and test to verify your changes.

<br>


## The `const` keyword

In C++, variables are *mutable* by default: they can be modified at any point,
whether at *instantiation* (when they're created and initialised) or later on
while the code is running. But it's often a good idea to *guard* variables that
you know shouldn't be modified, which can be done by modifying their
declaration by adding the `const` keyword in front of their type.

For example, this declares a *constant* double-precision floating-point variable called
`pi`, initialised to the expected value (using the full precision for a 64-bit
floating-point number):
```cpp
const double pi = 3.141592653589793115997963468544185161590576171875;
```
Once *instantiated* (declared), the compiler will ensure none of your code can
modify this variable. This provides a strong guarantee that this value can
safely be used anywhere else and will have the expected value. But it also
allows potential mistakes to be caught by the compiler, *before* your code is
actually executed, rather than at some random time when your code is running.

<br>

> ▶️ Modify your code with the constant `pi` as above, then try to modify it
> (e.g. multiply it by 2). How does the compiler handle this case? 

> [!TIP]
> Make a note of the language used by the compiler for these types of errors:
> you may very well encounter such error messages later on in the course, and
> it's much easier to understand them when you've seen them before.

<br>

Using the `const` keyword means that the corresponding variable needs to be
initialised immediately *within its declaration*. 

<br>

> ▶️ Modify your code to declate the constant `pi`, but initialise it to the
> correct value in the next statement, as shown below:
>
> ```cpp
> const double pi;
> pi = 3.141592653589793115997963468544185161590576171875;
> ```
> How does the compiler handle this?

<br>

The `const` keyword makes good sense when declaring constants, like the example
above. But it also makes sense in other contexts, which we'll encounter later
on in the course.


# Interacting with the terminal: standard input & output

The simplest way to interact with our program is by printing text to the
terminal, and accepting user input from the terminal. This is done via the
program's *standard output* and *standard input* streams, which are a standard
component of any program (whether in C++ or any other programming language).

## Standard output: `std::cout`

We have already seen the use of `std::cout` to stream output to the terminal
using the *stream insertion* operator: `<<`:
```cpp
std::cout << "some text\n";
```
We can trivially output a text string, but as we have already seen, other
variables can also be fed into the standard output stream, and will
automatically be converted to an appropriate text representation:
```cpp
int x = 10;
float f = 3.14159;

std::cout << "x = " << x << "\n";;
std::cout << "f = " << f << "\n";
```
which would produce the output:
```
x = 10
f = 3.14159
```

We've also already seen that the stream insertion operator can be used multiple times on the same line, one after the other, to allow more complex output to be produced.

Finally, we will typically want to add a newline character (`\n`) at the end of each line to ensure any subsequent output (or the terminal prompt) does not keep flowing along the same line.

> [!NOTE]
> The C++ standard provides a specific object intended to be used as the newline symbol: `std::endl`. You will very likely come across it on many tutorials and other projects. It can be used instead of `\n`, but it must be fed into `std::cout` on its own. For example, the previous code could just as easily be written as:
> ```cpp
> ...
> std::cout << "x = " << x << std::endl;
> std::cout << "f = " << f << std::endl;
> ```
> Indeed, this is probably what most online C++ tutorials would recommend, and you are welcome to use it in your own code. 
> 
> There is however one non-trivial difference between `"\n"` and `std::endl`: the second one *also* causes the stream (`std::cout`) to be *flushed*. What this means from a technical standpoint is beyond the scope of this course, but it can have performance implications (for those who are interested, see [here for details](https://medium.com/@themritunjai/n-vs-endl-in-c-which-should-you-use-and-why-it-matters-15be209d5b7a)). For this reason, even [the C++ core guidelines recommend avoiding `std::endl`](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#slio50-avoid-endl)...

## Standard input: `std::cin`

We can also read input from the terminal using `std::cin`, which works similarly to `std::cout`, but this time we need to use the *stream extraction* operator (`>>`), which waits for the user to type the text, and then sets the corresponding variable in our program to the expected value, converted to the data type of that variable. 

<br>

> ▶️ Modify your code to read an integer value from the terminal, and store it in a variable `x`. For example:
> 
> ```cpp
> int x;
> std::cin >> x;
> std::cout << "We read the integer value " << x << "\n";
> ```
> 
> Compile and run your code. What does it do? 
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/reading_from_standard_input/main.cpp)*

<br>

If we run this code, the program will wait for us to type a number (for example, `165`), and once we have pressed the `enter` key (⏎), will convert the text "165" to the `int` binary representation of the number 165 and store it in the variable `x`.

<br>

> ▶️ Modify your code to *prompt* the user to type in an integer, to avoid them
> wondering why your program appears to have stalled. You can do this by
> adding a statement like this one:
>
> ```cpp
> std::cout << "Please enter an integer value: ";
> ```
> before the call to `std::cin`. Compile and run your code. Does this help to
> avoid unnecessary confusion?
>
> Note that in the above, the prompt string does not end with a newline: this
> is deliberate, and means the user's input will appear *after* the prompt, on
> the same line. Try adding a newline at the end of the prompt. Whether you
> prefer the user's typed input to appear at the end of the line or on its own
> on the next line is a matter of personal preference!
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/reading_from_standard_input_with_prompt/main.cpp)*

<br>


As with `std::cout`, the stream extraction operator can be used multiple times
on the same line, as required. This can be used to read values into multiple
variables, which do not need to be of the same type.

<br>

> ▶️ Modify your code to read two floating-point values, `x` & `y`, from the
> terminal, then print out their values and the result of their multiplication.
> Make sure to *prompt* the user so they know they're expected to enter 2
> numbers. Use a single use of `std::cin` to read both values. When reporting
> the values back to the user, make it clear which variable is which, and what
> computation was performed to get the final result. 
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/reading_two_values_from_standard_input/main.cpp)*

<br>



# Control flow

[Control
flow](https://www.geeksforgeeks.org/computer-science-fundamentals/control-flow-statements-in-programming/)
refers to mechanisms provided by the language to alter the flow of operations,
often based on some condition determined at run-time, while the program is running.
There are three broad types: conditional statements, looping statements, and
jump statements.

## Conditional statements

### The `if-else` statement

The `if` statement allows us to execute some code if a condition is `true`. 
In its simplest form, it looks like this:
```cpp
if (condition)
  statement;
```
In the above:
- `condition` is an expression that can evaluate to `true` or `false`
- `statement` is the section of code to run if `condition` is `true`

It's also possible to provide an `else` clause, to provide *different* code to
be executed if `condition` evaluates to `false`. This looks like this:
```cpp
if (condition)
  statement_if_true;
else
  statement_if_false;
```

If statements can also be *nested*:
```cpp
if (condition) {
  if (some_additional_condition)
   statement_1;
  else
   statement_2;
}
```
or *chained*:
```cpp
if (condition)
  statement_1;
else if (other_condition)
  statement_2;
else
  statement_3;
```

### Conditional operators

Any expression that can be evaluated to `true` or `false` can be used as the
`condition` in an `if` statement. This includes any number: zero will evaluate
to `false`, anything else to `true`. Any of the following operators will return
a `bool`: 
```cpp
a == b        // true if a is equal to b
a != b        // true if a is NOT equal to b
a < b         // true if a is less than b
a > b         // true if a is greater than b
a <= b        // true if a is less than or equal to b
a >= b        // true if a is greater than or equal to b
```

<br>

> ▶️ Modify your program to prompt the user to enter a floating-point value, read it from `std::cin`, then report to the user whether the square of the value entered exceeds a threshold of 50
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/conditional_operator_1/main.cpp)*

<br>

> ▶️ Modify the program you wrote in the previous example to report an error to
> the user if the value they entered is less than or equal to zero, and if not
> perform the same check as above.
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/conditional_operator_2/main.cpp)*

<br>

These can also be combined using *logical operators* to form compound expressions:
```cpp
cond1 && cond2        // true if cond1 and cond2 are both true
cond1 || cond2        // true if either cond1 or cond2 are true
!condition            // true is condition is false
```

<br>

> ▶️ <a name=bmi-example>BMI calculator:</a> modify your code to prompt the user to enter two
> floating-point values, corresponding to weight (in kg) and height (in m).
> Read these values from `std::cin`. Check that they fall within a reasonable
> range (20 → 300 for weight, 0.50 → 2.5 for height), and produce a warning if
> the values fall outside that range. Compute the BMI as weight divided by
> height squared, and report that value to the user.  Then report to the user
> which category the computed BMI falls into:
> - BMI < 18.5: *underweight*
> - 18.5 ≤ BMI < 25: *healthy*
> - 25 ≤ BMI < 30: *overweight*
> - BMI ≥ 30: *obese*
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/bmi_calculator/main.cpp)*

<br>

#### The ternary operator

For *very* simple cases, we can use the [ternary or conditional
operator](https://www.geeksforgeeks.org/cpp/cpp-ternary-or-conditional-operator/)
instead a full-blown `if-else` statement. For example, we can use an `if-else`
statement to take the absolute value of a variable:
```cpp
float val = -2.34;

...

float abs_val; 
if (val >= 0) 
  abs_val = val;
else
  abs_val = -val;
```
But we can also express the same idea much more concisely using the ternary
(`?:`) operator:
```cpp
float val = -2.34;

...

float abs_val = val >= 0 ? val : -val;
```

The syntax for this operator is a little different from other operators in that
it expects *three* operands (hence the name *ternary*), but it is otherwise
relatively simple:
```cpp
return_value = condition ? value_if_true : value_if_false;
```
The ternary operator can sometimes be used to good effect to keep code clean
and concise. However, it is also very easy to abuse its use in more complex
situations, which typically ends up obscuring the *intent* of the code. When
considering whether to use the ternary operator or an `if-else` statement,
consider how easy it is for someone not familiar with your code to understand
it &ndash; bearing in mind that often, that will include your future self!

### Compound statements

The form we gave for the `if` statement only allows for a single statement to be executed:
```cpp
if (condition)
  statement;
```
If we need to execute more than a single statement, we can use curly brackets
(braces) to group multiple statements into a single [compound
statement](https://www.geeksforgeeks.org/compound-statements-in-cpp/) (also
known as a *block*): 
```cpp
if (condition) {
  statement 1;
  statement 2;
  ...
  statement N;
}
```

<br>

> ▶️ Modify the BMI computation code you produced above so that the initial
> check for the values performs the following actions:
> - notify the user that their values are out of the expected range (ideally
>   telling them exactly which one)
> - return immediately from `main()` with a non-zero exit code (i.e. `return
>   1;`)
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/bmi_calculator_with_check/main.cpp)*

<br>


### The `switch` statement

The `if` statement is by far the most common structure for conditional
execution, but other forms exist. [The `switch`
statement](https://www.geeksforgeeks.org/cpp/switch-statement-in-cpp/) allows
you to execute different sections of code by matching the *value* of a
variable or expression. It takes this general form:
```cpp
switch (var) {
  case value1:
    statement;
    ...
    statement;
    break;
  case value2:
    statement;
    break;
  ...
  default:
    statement;
}
```
The `switch` keyword denotes the start of our conditional section of code, and 
`var` is the variable whose value will determine the block of code to run.
For each value of `var` that we want to handle (e.g `value1`), we use the
`case` keyword to label the matching section of code,  followed by the value to
match and a colon (`:`). Note that we can only match single values &ndash; not
a *range* of values: the variable `var` is matched against each `case` by
value, as it is.

The code to be run in this case is then inserted immediately after that . This
can consist of multiple lines &ndash; no need for braces here &ndash; but we do
need to close off the last statement of the code for that case with the `break`
keyword (more on the `break` statement shortly)! Without the `break`, execution
will continue straight into the following `case` statement!

We can also have a catch-all `default` label at the end, which will be executed
in case none of the other labels matched.

<br>

> ▶️ Write a C++ program to prompt the user for an integer corresponding to the
> day of the week, with 1 → Monday, 2 → Tuesday, etc, then print out the
> *name* of the corresponding day of the week (i.e. 'monday', 'tuesday', etc.).
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/weekday/main.cpp)*

<br>

## Looping statements

### The `for` loop

The standard `for` loop takes this form:
```cpp
for (init-statement ; condition ; expression)
  statement;
```
- `init-statement`: *(optional)* a declaration and/or expression to be evaluated before the first iteration.
- `condition`: a test to determine whether to perform the next iteration. If `false`, the loop will terminate.
- `expression`: an action to perform after completion of each iteration

To illustrate, a very common use case it to *iterate* over a section of code
multiple times. For example:

```cpp
#include <iostream>
#include <cmath>

int main ()
{
  for (int n = 0; n < 10; n++)
    std::cout << "2^" << n << " = " << std::pow (2, n) << "\n";

  return 0;
}
```

- For the `init-statement`: declare a variable of type `int` (an integer) and
  initialise it to zero; this will serve as our *counter* for the loop.
- For the `condition`: keep iterating while the counter is less than 10
- For the `expression`: increment the counter by one. Note the use of the
  *postfix increment operator*: this is equivalent to `n = n + 1`, or `n += 1`
  (see above).
- For the `statement`, we display the value of that element along with the
  result of raising 2 to that power on the terminal (the [standard
  output](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_%28stdout%29),
  `std::cout`).

This little program will produce the output:
```
2^0 = 1
2^1 = 2
2^2 = 4
2^3 = 8
2^4 = 16
2^5 = 32
2^6 = 64
2^7 = 128
2^8 = 256
2^9 = 512
```

<br>

> ▶️ Write a C++ program to print out all factors of the number 462.
>
> Remember that a *factor* is a number (greater than 1) that divides the number
> exactly, without leaving a remainder.
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/factors_of_462/main.cpp)*

<br>

It is also common to write *nested* `for` loops: for each interation of the
*outer* loop, the program will run all iterations of the *inner* loop. For
example, the following will print all numbers from 0 to 100 as a 10×10 grid, by
looping over all rows, and for each row, printing all entries for each column:
```cpp
int n = 0;
for (int row = 0; row < 10; row++) {
  for (int col = 0; col < 10; col++)
    std::cout << n++ << " ";
  std::cout << "\n";
}
```

<br>

> ▶️ Write a C++ program to print out all prime numbers up to 100
>
> Remember that a prime number is a number that cannot be factorised: it cannot
> be divided by any other integer (greater than 1) without leaving a remainder.
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/primes_to_100/main.cpp)*

<br>

The `for` loop is by far the most commonly-used looping structure, but others
exist and are sometimes more appropriate. 


### The `while` loop

The `while` loop takes this form:
```cpp
while (condition)
  statement;
```
This will keep running `statement` as long as `condition` is true.

<br> 

> ▶️ Write a C++ program to approximate the value of π using the infinite
> series:
>
> $$ \frac{\pi ^2}{6} = \sum_{n=1}^\infty \frac{1}{n^2} = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} - \ldots $$
>
> Use a `while` loop, until the size of the next term to be added falls below a
> tolerance value of $10^{-15}$.
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/approximate_pi/main.cpp)*

<br>

> [!TIP]
> To compute the square root of a number, you can use [the `std::sqrt()`
> function](https://en.cppreference.com/w/cpp/numeric/math/sqrt.html). To use
> it, you will need to include the `<cmath>` header.

<br> 

### The `do-while` loop

The `do ... while` loop takes this form:
```cpp
do
  statement;
while (condition);
```
This will also run `statement` as long as `condition` is true. The difference
with the regular `while` loop is that `condition` is tested *after* running
`statement`. This is useful in situations where the body of the loop needs to
run at least once. 

<br> 

> ▶️ Write a C++ program to find the approximate solution to the equation:
>
> $$ x^2 - 7x + 1 = 0 $$
>
> using the iteration:
>
> $$ x_{n+1} = \sqrt{7x_n-1} $$
>
> Use a `do`-`while` loop, until $|x_{n+1}-x_n| < 10^{-12}$. 
> Verify your answer does indeed (approximately) solve the problem by
> substituting the value you obtained back into the original quadratic.
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/solve_quadratic_by_iteration/main.cpp)*

<br>

> [!TIP]
> To compute the absolute value of a number, you can use [the `std::abs()`
> function](https://en.cppreference.com/w/cpp/numeric/math/abs.html). To use
> it, you will need to include the `<cmath>` header.

<br> 



## Jump statements

### the `break` statement

The `break` statement can also be used within `switch` statements or loops to
terminate the execution of the current iteration or `switch` block, and
immediately return control to the code after the loop or `switch`.

For example:
```cpp
bool match_found = false;
for (int n = 0; n < 100; ++n) {
  if (matches_criterion (n)) {
    match_found = true;
    break;
  }
}
```

<br>

> ▶️ Modify the code you wrote to print out all prime numbers up to 100, using
> the `break` statement to avoid needlessly checking all remaining factors if
> the number is already known not to be a prime.
>
> *[🔍 check your answer](../blob/1B_answers/examples/1B/primes_to_100_with_break/main.cpp)*

<br>

### The `continue` statement

The `continue` statement can also be used with loops. It also stops the current
iteration, but in this case it immediately moves onto the next one.

For example:
```cpp
for (int n = 0; n < data.size(); ++n) {
  if (!need_to_process (n))
    continue;
  perform_intense_processing (data[n]);
}
```

### The `return` statement

The `return` statement is used to exit the current function, potentially
returning a value to the caller of the function. We'll see more about this when
we cover *functions*.


# Summary

- C++ is a *statically-typed* language: the type of each variable must be
  declared before use, and cannot be changed once declared.
- There are a number of basic data types to represent integers, floating-point
  values, and boolean (true/false) values.
- There are lots of *operators* that can be used to perform essential
  mathematical, logical and comparison operations.
- The C++ standard provides more complex data types to store *strings* and
  *vectors*.
- The flow of execution through your code can be controlled by means of
  *conditional, looping and jump statements*.
