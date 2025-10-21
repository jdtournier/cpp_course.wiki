# Variables, data types, and control flow
### Week 1, session 2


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
In this case, the variable is left *uninitialised*: its value is undefined, and
could be different every time the program is run. 

> ⚠️ Using undefined variables is a major source of errors and bugs. Be very
> careful with uninitialised variables! If in doubt, always assign your
> variables the value you were actually expecting (which will often be zero).

As another example, this defines a floating-point value called `weight`, and
initialises it to the value 71.23:
```cpp
float weight = 71.23;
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
> In the above, note that we are using the *insertion operator* (`<<`) multiple
> times in the same statement. This allows us to produce more complex output as
> required. In this case, we can printing the text `x = `, followed by the
> value contained in the variable `x`, followed by a newline. The compiler can
> tell that we need to print a variable of type `int`, and will therefore
> perform the necessary conversion from the 32-bit binary representation for an
> `int` to its human-readable text equivalent. 
>
> Compile and run the program, [as shown in the last session](Worksheet-1A#compiling-the-code).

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

> ▶️ Try modifying your program to assign a specific value to your variable.
> Compile and run your program to verify that the variable has indeed been set
> to that value.

> ▶️ Try modifying your program to declare and print a variable of different type. 
> Compile and run your program to verify that the variable has indeed been set
> to that value.

> ▶️ Try modifying your program to declare a variable of type `int`, but assign
> a floating-point value to it (e.g. 29.234).
> Compile and run your program: what value was the variable actually set to?

> ▶️ Try modifying your program to declare a variable of type `unsigned int`,
> but assign a negative value to it (e.g. -2).
> Compile and run your program: what value was the variable actually set to?

> ▶️ Try modifying your program to declare a variable of type `short int`,
> but assign a larger value to it than can be repesented using 16 bits (e.g. 40000).
> Compile and run your program: what value was the variable actually set to?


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


### Operator precedence

- First: increment, decrement
- Second: multiply, divide, modulo
- Third: addition, subtraction

> ▶️ According to these rules, what is the output of `6 +  3 * 4 / 2 + 2` ?
> Modify your program to verify your answer.

Don't hesitate to use brackets to clarify!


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
greatest range and/or precision

## Integer vs. Floating-point arithmetic

Be careful with performing integer arithmetic, as the result can be different
to floating point arithmetic! 

For example: 
- `1 / 3` evaluates to `0`: two integer inputs will force an integer output.
- but `1.0 / 3` evaluates to `0.33`: the `int` 3 will be implicitly converted
  to `float` thanks to the rules above.

This can leads to problems especially when computing values from hard-coded
constants, since the compiler will represent a value written as an integer as
an `int` by default. Using the above example, this statement assigns the value
zero to our variable `f`:
```cpp
float f = 1/3;   // <== f is assigned the value 0!
```
because both `1` and `3` are written as integers, forcing the use of integer
arithmetic in the division. This can be avoided by writing instead:
```cpp
float f = 1.0/3.0;   // <== f now contains the expected value
```
which forces the compiler to interpret both numbers as floating-point values.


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

Using the `const` keyword means that the corresponding variable needs to be
*initialised* immediately within its declaration. For example, the following
would not be allowed:
```cpp
const double pi;
pi = 3.141592653589793115997963468544185161590576171875;
```

The `const` keyword makes good sense when declaring constants, like the example
above. But it also makes sense in other contexts, which we'll encounter later
on in the course.


# Interacting with the terminal: standard input & output

The simplest way to interact with our program is by printing text to the
terminal, and accepting user input from the terminal. This is done via the
program's *standard output* and *standard input* streams, which are a standard
component of any program (whether in C++ or any other programming language).

## Standard output: `std::cout`

We have already seen the use of `std::cout` to stream output to the terminal.
This is typically done using the *stream insertion* operator: `<<`:
```cpp
std::cout << "some text\n";
```
While we can trivially output a text string, other variables can also be fed
into the standard output stream, and will automatically be converted to an
appropriate text representation:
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

In the above, you'll note that the stream insertion operator can be used
multiple times on the same line, one after the other, to allow more complex
output to be produced.

Note the use of the newline character (`\n`) at the end of each line: without
this, the text would keep flowing along the same line!


## Standard input: `std::cin`

We can also read input from the terminal using `std::cin`, which works
similarly to `std::cout`, but this time we need to use the *stream extraction*
operator to wait for the user to type the text, and then set the corresponding
variable in our program to the expected value, converted to the data type of
that variable. For example:
```cpp
int x;

std::cin >> x;
```
If we run this code, the program will wait for us to type a number (for
example, `165`), and once we have pressed the `enter` key (⏎), will convert the
text "165" to the `int` binary representation of the number 165 and store it in
the variable `x`.

As with `std::cout`, the stream extraction operator can be used multiple times
as required:
```cpp
int x;
float y;

std::cin >> x >> y;
```
If we run this code, the program will wait for us to type the two numbers (for
example, `165 56.3`), and once we have pressed the `enter` key (⏎), will convert the
text "165" to the `int` binary representation of the number 165 and store it in
the variable `x`, and convert the text "56.3" to the `float` binary
representation for the number 56.3 and store it in the variable `y`.

In practice, it is a good idea to *prompt* the user to enter the required
variable, using `std::cout` first. For example:
```cpp
int x;
float y;

std::cout << "Please enter an integer and a floating-point value: ";
std::cin >> x >> y;

std::cout << "You entered the values " << x << " and " << y << "\n";
```

# More complex data types

C++ provides many more data types than the basics ones introduced above. Two of
these are extremely useful and very widely used, and it's a good idea to become
familiar with them early on. These include:

- `std::string`: a *class* to hold an array of characters, used to represent
  *text*

- `std::vector<...>`: a *template class* used to hold an array of any other
  type

We will cover *classes* and *templates* in more detail later in the course.
For now, we will simply look at how to use them.


## The `std::string` class

To use this class, we need to *include* the `<string>` *header*:
```cpp
#include <string>
```
We can then declare a string called `mesg`:
```cpp
std::string mesg;
```
or declare a string called `mesg`, initialised with the content "hello":
```cpp
std::string mesg = "some text";
// or equivalently:
std::string mesg ("some text");
```
We can retrieve the length of the string (as an integer), or check whether
it is empty (zero-length):
```cpp
mesg.size();
// or equivalently:
mesg.length();
// check if empty:
if (mesg.empty()) ...
```
> 💡 You will learn about the `if` statement further down.

> **The dot operator**
>
> In the previous example, you will have noticed the use of syntax of this form:
> ```cpp
> mesg.size();
> ```
>
> We are using the [*dot
> operator*](https://www.geeksforgeeks.org/dot-operator-in-cpp/), which provides
> direct access to members of an *object*. It takes this general form:
> ```
> variable.member
> ```
> - `variable` is an *instance* of an object (a *class* or *struct* &ndash; we'll cover these later)
> - `member` is a variable or function that is a member of that object
>
> We will cover this in detail in future sessions. For now, it is sufficient to
> think of the dot operator as a kind of possessive: `variable`'s `member` (or
> the `member` of `variable`)
> - for example, `mesg.size()` is equivalent to: `mesg`'s `size()`


We can retrieve a single character at index `n`:
```cpp
mesg[n];
```
> **Array indexing**
>
> Note that the first character in the string is at index `0`
> - this differs from Matlab, where the first element is at index `1`.
> - starting at zero is how arrays are indexed in many (if not most) programming languages.
>
> For a vector `vec` of size `N`:
> - the first element is at `vec[0]`
> - the last element is at `vec[N-1]` (or alternatively: `vec[vec.size()-1]`)
>
> What happens if you use an index less than zero, or greater than `N-1`?
> - there is [no bounds checking](https://www.geeksforgeeks.org/accessing-array-bounds-ccpp/) (by default) in C++!
> - an *out-of-bounds access* leads to so-called [undefined behaviour](https://en.wikipedia.org/wiki/Undefined_behavior):
>   - the program may run fine with no visible side-effects
>   - the program may crash
>   - the program may run fine at that point, but crash later
>
> ⚠️ An out-of-bounds access can be exploited by hackers, and is [the biggest
> security risk in software](https://www.theregister.com/2023/06/29/cwe_top_25_2023/)!

We can set the character at index `n` to the letter `a`:
```cpp
mesg[n] = 'a';
```
We can det the string to a different set of text, discarding previous contents:
```cpp
mesg = "Hello";
```

> ⚠️ Note the use of *single* inverted commas (`'`) to enclose single
> characters, and *double* inverted commas (`"`) for full strings. 
> This is important: single characters are of type `char`, while full strings are
> *arrays* of `char`: they are fundamentally different types.


We can append text to a string:
```cpp
mesg += " World!"    // mesg now contain "Hello World!"
```
or concatenate two strings together (this returns a new `std::string`):
```cpp
mesg + " How are you?";

// typical use case:
std::cout << mesg + " How are you?\n";
```
We can clear the string (empty it):
```cpp
mesg.clear();
```


To check whether two strings are identical:
```cpp
if (mesg == "some string") ...
// or assuming there is another std::string called 'other':
if (mesg == other) ...
```

We can also check whether the string starts with (or ends with) a certain prefix or suffix:
```cpp
if (mesg.starts_with ("prefix")) ...
if (mesg.ends_with ("suffix")) ...
```

To find the index of the first occurence of a given sub-string:
```cpp
auto n = mesg.find ("World");
// note: this returns the special value 'std::string::npos' if no match found
```

The `std::string` class offers a lot more functionality than presented here.
However, the information above should already provide you with the necessary
tools to tackle most tasks. For full details, have a look online
([cppreference](https://en.cppreference.com/w/cpp/string/basic_string),
[cplusplus](https://cplusplus.com/reference/string/string/),
[GeeksForGeeks](https://www.geeksforgeeks.org/strings-in-cpp/), ...)


## The `std::vector` class

The `std::vector` class is used to store a *dymically-sized* array of items of
some data type. Here, dynamically-sized means the size of the vector can be
modified while the program is running (in contrast to *fixed-sized arrays*,
whose size is set at compile time, and cannot be changed later while the
program is running). It can be used in a similar way to the `std::string`
class. 

The `std::vector` class is part of the [C++ Standard Template
Library](https://www.geeksforgeeks.org/the-c-standard-template-library-stl/)
(STL), and is an example of a *template* class: it is a *generic* container,
which can be used to contain other data types. 

To use it, we need to *include* the `<vector>` header file:
```cpp
#include <vector>
```
The other main difference is the way the class is *declared*. In particular, we
need to specify the *type* of the elements to be stored in the vector within
angled brackets (`<>`):

| code | description |
|----|----|
| `std::vector<int> ivec;` | Declare an empty vector of `int` |
| `std::vector<float> fvec;` | Declare an empty vector of `float` |
| `std::vector<std::string> svec (10);` | Declare a vector of `std::string`, with 10 elements |
| `std::vector<int> ivec (20, 0);` | Declare a vector of `int` of size 20, all initialised to zero |

The *contained* data type is part of the type of a `std::vector`:
- `std::vector` itself is not a type &ndash; you cannot create a variable of type
  `std::vector`
- `std::vector<float>` is a proper data type

We will learn more about templates (much) later in the course.


Usage is otherwise similar to the `std::string` class:
```cpp
std::vector<float> vec (10, 0.0);
int n = vec.size();
if (vec.empty()) ...
float val = vec[3];
vec[2] = val;
vec.clear();
```

The `std::vector` class does however have a few other methods that are
important to know about:

- The `push_back()` method *appends* the value provided to the end of the
  vector, making the vector *grow* in size by one element as a consequence:
  ```cpp
  std::vector<int> vec;

  vec.push_back (1);
  vec.push_back (6);
  vec.push_back (10);

  // vec now has size 3:
  std::cout << "vec now has size " << vec.size() << "\n";
  ```
- The `pop_back()` method removes the last element, shrinking the
  vector by one.
- The `resize()` method can be used to grow or shrink the vector to the desired
  size, optionally setting any newly-added elements to the value specified:
  ```cpp
  std::vector<int> vec = { 3, 6, 9, 12, 15 };

  vec.resize (3);
  // vec now contains { 3, 6, 9 }

  vec.resize (6, 4);
  // vec now contains { 3, 6, 9, 4, 4, 4 }
  ```

Look online for further details about the `std::vector` class
([cppreference](https://en.cppreference.com/w/cpp/container/vector),
[cplusplus](https://cplusplus.com/reference/vector/vector/),
[GeeksForGeeks](https://www.geeksforgeeks.org/vector-in-cpp-stl/), ...)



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
be executed if `condition` evaluates to false. This looks like this:
```cpp
if (condition)
  statement_if_true;
else
  statement_if_false;
```

If statements can also be *nested* or *chained*, for example:
```cpp
if (condition) {
  if (some_additional_condition)
   statement_1;
  else
   statement_2;
}
```
or:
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

These can also be combined using *logical operators* to form compound expressions:
```cpp
cond1 && cond2        // true if cond1 and cond2 are both true
cond1 || cond2        // true if either cond1 or cond2 are true
!condition            // true is condition is false
```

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

### The `switch` statement

The `if` statement is by far the most common structure for conditional
execution, but other forms exist. The `switch` statement allows you to execute
different sections of code depending on the *value* of a variable. It takes this
general form:
```cpp
switch (variable) {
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
`variable` is the variable whose value will determine the block of code to run.
For each value of `variable` that we want to handle (e.g `value1`), we use the
`case` keyword to label the matching section of code,  followed by the value to
match and a colon (`:`).
The code to be run in this case is then inserted immediately after that . This
can consist of multiple lines &ndash; no need for braces here &ndash; but we do
need to close off the last statement of the code for that case with the `break`
keyword (more on the `break` statement shortly)!

We can also have a catch-all `default` label at the end, which will be executed
in case none of the other labels matched.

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

To illustrate, a very common use case it to *iterate* over each element in a
vector or array. For example:

```cpp
#include <iostream>
#include <vector>

int main ()
{
  std::vector<int> vec = { 8, -2, 31 };

  for (int n = 0; n < vec.size(); n++)
    std::cout << "element " << n << ": " << vec[n] << "\n";

  return 0;
}
```

> 💡 Note the use of *list initialisation* to set up the vector `vec`. [See
> here](https://www.geeksforgeeks.org/cpp/initialize-a-vector-in-cpp-different-ways/)
> for a list of all the different ways you can initialise a `std::vector`.

- For the `init-statement`: declare a variable of type `int` (an integer) and
  initialise it to zero; this will serve as our *counter* for the loop.
- For the `condition`: keep iterating while the counter is less than the size
  of our container
- For the `expression`: increment the counter by one. Note the use of the
  *postfix increment operator*: this is equivalent to `n = n + 1`, or `n += 1`
  (see above).
- For the `statement`, we display the value of that element along with its
  position (`n`) on the terminal (the [standard 
  output](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_%28stdout%29), `std::cout`).

This little program will produce the output:
```
element 0: 8
element 1: -2
element 2: 31
```

### The range-based `for` loop

Iterating over *containers* (such as a `std::vector`) is such a common
operation that modern C++ introduced a simpler and safer way to do this: the
[range-based for loop](https://www.geeksforgeeks.org/range-based-loop-c/),
which looks something like this:

```cpp
for (auto item : vec)
  statement;
```

- the `for` keyword declares the start of the loop
- `vec` is the *container* (e.g. a `std::vector`) whose elements we wish to iterate over
- `item` is the variable that will contain a *copy* of each element for processing within the loop
- `auto` is a special keyword, requesting that the compiler *deduce* the type
  of `item` from the context. 
  > 🎓 Technically, what we need to specify here is the
  > *type* of `item`, but the `auto` keyword means we can leave it up to the
  > compiler to work this out, based on the type of element stored in `vec`.
- `statement` is the code to execute for each iteration (for each element in `vec`)

In the example below, we iterate over the contents of `vec`, and print out each
element on its own line:
```cpp
#include <iostream>
#include <vector>

int main ()
{
  std::vector<int> vec = { 8, -2, 31 };

  for (auto x : vec)
    std::cout << x << "\n";

  return 0;
}
```

This little program will produce the output:
```
8
-2
31
```

This form of looping is not only cleaner, it is also more *expressive* (it's
more obvious that we are iterating over the container) and *safer* (less
chance of us making mistakes with the bounds checks, etc). The recommendation
is to always use a range-based `for` loop where appropriate, and only use a
standard `for` loop in the (rare) cases where a range-based `for` loop can't be
used (for example, if you need access to the *index* of each element within the
loop, as we did in the previous example).


The `for` loop is by far the most commonly-used looping structure, but others
exist and are sometimes more appropriate. 

### The `while` loop

The `while` loop takes this form:
```cpp
while (condition)
  statement;
```
This will keep running `statement` as long as `condition` is true.

### The `do-while` loop

The `do ... while` loop takes this form:
```cpp
do
  statement;
while (condition);
```
This will also run `statement` as long as `condition` is true. The difference
with the regular `while` loop is that `condition` is tested *after* running
`statement`.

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

### the `continue` statement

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

### the `return` statement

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
