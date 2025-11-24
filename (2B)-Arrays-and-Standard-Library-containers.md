# C-style arrays

## What is an array? 
An array is a data structure used to store a sequence of values of the same type inside a contiguous block of memory. The values are commonly
referred to as elements. 
In general, the basic syntax to declar an array is `dataType arrayName[arraySize];` 

For example we could define an array of 10 integers as follows: 

```cpp
int myIntArray[10];
```

or an array of 4 floats as

```cpp
float myFloatArray[4];
```

These two instructions create two arrays called _myIntArray_ and _myFloatArray_ capable of storing, resepctively, 10 integers and 4 floats in consecutive memory locations.

Defining an array in C++ does not mean that its elements are initialised their values will be undefined until we initialise them

## Array Size 
In C++, the array size is specified in square brackets after the variable name.

A key limitation of C-style arrays is that their size must be known at compile time. In other words, **the compiler must know the number of elements in advance.**


✅ Valid:
```cpp
const int N = 10;
float samples[N];
```
 ❌ Invalid:
```cpp
int n;
std::cin >> n;
float samples[n];   // ❌ not allowed in standard C++
```

**C++ does not perform automatic bounds checking.**
Accessing outside the valid index range leads to undefined behaviour and often causes a runtime error.

## Initialization Methods

Arrays can be initialized in several ways:

1. **Initialization at declaration**

    The iniatial values can be listed inside braces {} when the array is declared:

    ```cpp
    int primes[5] = {2, 3, 5, 7, 11};
    ```

    The array has 5 elements, all provided by the initializer list.

2. **Partial initialization**
    ```cpp
    int primes[5] = {2, 3, 5};  // size is 5
    ```
    The values will be assigned sequentially. The first element (index 0) will be 2, second will be 3, and so on. The remaining elements are automatically initialised to zero: This is called .
3.  **Omitting the size during initialization**

    The compiler can infer the size of the array from the initializer list:
    ```cpp
    int primes[] = {2, 3, 5, 7, 11};  // size is 5
    ```
  
## Accessing elements

Once an array has been declared, we can only access and assign to individual elements, not the array as a whole. We can read or modify its elements using the subscript operator **[]**, which takes an integer index.

For example:
```cpp
int myIntArray[10];

myIntArray[0] = 7;  // assign 7 to the first element 
myIntArray[1] = 5;  // assign 5 to the second element
```

```cpp
int number = myIntArray[1];   // assign myIntArray[1] to number
                              // (number becomes 5)
```

## Zero-Based Indexing
C++ arrays use **zero-based indexing**.
This means:

- the first element is at index 0
- the last element is at index arraySize - 1

For example, if I have an array of 5 integers: 
```cpp
int myArray[5]
```
Valid indeces are: 0, 1, 2, 3, 4

Trying to access 
```cpp
myArray[5] //out of bounds
myArray[-1] //invalid value 
```
will generate undefined behaviour


> [!NOTE]
> - Array indices start at 0 (zero-based indexing). 
> - Valid indices for an array of size N go from 0 to N-1. 
> - Accessing an invalid index results in undefined behaviour, which typically causes a runtime error or memory corruption.
> 

To process every element in an array, we typically use a loop. Among all loop types, the for loop is the most common and convenient when working with arrays.

**Classic for loop:** gives explicit control over the index and is necessary when you need to know the position of each element.

```cpp
int scores[5] = {10, 20, 30, 40, 50};

for (int i = 0; i < 5; i++) {
    std::cout << "Element " << i << ": " << scores[i] << std::endl;
}
```
**Range-based for loop (C++11 and later):**  modern C++ encourages using the range-based for loop for readability and safety. This is the preferred style whenever the index is not required.

```cpp
for (int value : scores) {
    std::cout << value << std::endl;
}
```

Advantages:
- No manual index handling.
- No risk of going out of bounds.
- Cleaner and more expressive.

<BR>

> ▶️ Exercise
>Write a C++ program that:
>Declares an array of 9 integers.
>Initialises it using a braced initializer list with numbers {1..9}.
>Uses a for loop to print each element and its index.
>Uses a range-based for loop to compute and print the sum of all elements.
>
*[🔍 check your answer](_Solutions-2B#1DArray_declaration)*
>
<BR>


**TODO:** add something about passing a C-style array to a function, since this is what we may end up using for argument parsing in session 3B.

## Multi-dimensional arrays


## Arrays and Pointers (The Crucial Link)

- Arrays are Pointers (Decay): Explain the fundamental concept that the name of
  an array variable acts as a pointer to its first element.
- Pointer Arithmetic: Introduce basic pointer arithmetic as it relates to
  arrays (e.g., `*(arrayName + i)` is the same as `arrayName[i])`.
- Passing Arrays to Functions: 
  - Explain how passing an array to a function actually just passes the address
    of its first element (pass-by-pointer/reference behaviour).
  - Discuss why you must also pass the size of the array to the function
    separately, as functions cannot determine the size of a C-style array
    automatically. 

## Limitations and Modern Alternatives (Best Practices)

- Fixed Size Limitation: Reiterate that the size cannot be changed after declaration.
- Bounds Checking (Lack Thereof): This is critical: highlight that C-style
  arrays offer no automatic boundary checks. Accessing `myArray[100]` for a
  10-element array is possible and leads to undefined behavior/crashes (a major
  security vulnerability).
- Modern C++ Alternatives:
  - std::vector: Introduce std::vector as the dynamic, resizable, safer container for general use.
  - std::array: Introduce std::array as the modern, safer alternative for fixed-size arrays that provides bounds checking and modern interface features. 

## Multidimensional Arrays

- 2D Arrays: Introduce 2D arrays as arrays of arrays (e.g., matrices).
- Syntax: int matrix[3][4];
- Access: Accessing elements with two indices: matrix[row][col].
- Passing 2D Arrays: Explain the complexities of passing 2D arrays to functions, which usually requires specifying the column size

# STL Containers

C++ provides many more data types than the basic ones introduced above. Two of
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

<br>

> ▶️ Modify your code to declare a string called `name`. Initialise it to your
> own name, then use it to print out the greeting `Hello NAME!` (substituting
> NAME with your own name). 

<br>

We can retrieve the length of the string (as an integer), or check whether
it is empty (zero-length):
```cpp
mesg.size();
// or equivalently:
mesg.length();
// check if empty:
if (mesg.empty()) ...
```

> [!NOTE]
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
> where `variable` is an *instance* of an object (a *class* or *struct* &ndash;
> we'll cover these later), and `member` is a variable or function that is a
> *member* of that object
> 
> We will cover this in detail in future sessions. For now, it is sufficient to
> think of the dot operator as a kind of possessive: `variable`'s `member` (or
> the `member` of `variable`). For example, `mesg.size()` is equivalent to:
> `mesg`'s `size()`

<br>

> ▶️ Modify your code to declare a string called `name`. Set its value by
> reading from the terminal (with a suitable prompt!), then use a single
> `std::cout` line to print out a message of the form:
> ```
> The word "INPUT" contains 5 characters.
> ```
> where `INPUT` was the string entered by the user.

> [!TIP]
> You may be wondering how to print out inverted commas `"`, given that this is
> the symbol used to delimit the string. This is another case where the escape
> `\` symbol comes in handy: you can use the *escape sequence* `\"` to print
> out inverted commas *without* terminating the string. 

<br>


We can retrieve a single character at index `n`:
```cpp
mesg[n];
```
> [!IMPORTANT]
> **Array indexing**
>
> Note that the first character in the string is at index `0`. This differs
> from Matlab, where the first element is at index `1`. Starting at zero is how
> arrays are indexed in many (if not most) programming languages.
>
> This means that for a vector `vec` of size `N`:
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
> An out-of-bounds access can be exploited by hackers, and is [the biggest
> security risk in software](https://www.theregister.com/2023/06/29/cwe_top_25_2023/)!

We can set the character at index `n` to the letter `a`:
```cpp
mesg[n] = 'a';
```

> [!IMPORTANT]
> Note the use of *single* inverted commas (`'`) to enclose single
> characters, and *double* inverted commas (`"`) for full strings. 
> This is important: single characters are of type `char`, while full strings are
> *arrays* of `char`: they are fundamentally different types.

We can assign a different set of text to the string, discarding previous contents:
```cpp
mesg = "Hello";
```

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

We can extract a substring from an existing `std::string` using [the `substr()`
method](https://www.geeksforgeeks.org/cpp/substring-in-cpp/):
```cpp
std::string filename = "myfile.txt";
std::cout << "substring of size 3 starting from 7th character is: \"" << filename.substr (7,3) << "\"\n";
```

<br>

> ▶️ Modify your code to promt the user for a filename, then read the filename
> from standard input into a `std::string`. Check whether the file ends with a
> `.txt` extension, and print out the filename with the `.txt` suffix removed
> (i.e. without the last 4 characters). 

<br>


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
(STL), and is an example of a [template
class](https://www.geeksforgeeks.org/cpp/templates-cpp/): it is a *generic*
container, which can be used to contain other data types. 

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
  `std::vector`.
- `std::vector<float>` is a proper data type.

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

- [The `push_back()`
  method](https://www.geeksforgeeks.org/cpp/vector-push-back-cpp-stl/)
  *appends* the value provided to the end of the vector, making the vector *grow*
  in size by one element as a consequence: i
  ```cpp
  std::vector<int> vec;

  vec.push_back (1);
  vec.push_back (6);
  vec.push_back (10);

  // vec now has size 3:
  std::cout << "vec now has size " << vec.size() << "\n";
  ```
- [The `pop_back()` method](https://www.geeksforgeeks.org/cpp/vector-pop-back-in-cpp-stl/)
  removes the last element, shrinking the vector by one.
- [The `resize()` method](https://www.geeksforgeeks.org/cpp/vector-resize-c-stl/)
  can be used to grow or shrink the vector to the desired size, optionally
  setting any newly-added elements to the value specified:
  ```cpp
  std::vector<int> vec = { 3, 6, 9, 12, 15 };

  vec.resize (3);
  // vec now contains { 3, 6, 9 }

  vec.resize (6, 4);
  // vec now contains { 3, 6, 9, 4, 4, 4 }
  ```

<br>

> ▶️ Modify your code (or create a new project) to declare a vector of `int`.
> Promt the user to enter a series of 3 integers on the terminal. Read in these
> values using `std::cin`, and *append* them to your vector using the
> `push_back()` method. Your program should then report the number of elements
> in the vector, their sum, and their product. 

<br>


Look online for further details about the `std::vector` class
([cppreference](https://en.cppreference.com/w/cpp/container/vector),
[cplusplus](https://cplusplus.com/reference/vector/vector/),
[GeeksForGeeks](https://www.geeksforgeeks.org/vector-in-cpp-stl/), ...)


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



## Passing containers as arguments to a function

- pass by const reference revisited


# Introducing Basic STL Algorithms

## The Philosophy of the STL

- Separation of Concerns: Explain the core STL philosophy: containers store
  data, algorithms operate on data, and iterators connect the two.
- Generic Programming: Introduce the concept that algorithms are generic
  (templates) and work on any container type that provides the required
  interface (iterators).
- Efficiency and Reliability: Discuss that STL algorithms are highly optimized
  and battle-tested, making them safer and more efficient than writing custom
  loops for common tasks.

## Iterators: The Bridge Between Containers and Algorithms

Iterators are crucial for the STL. They are the "interface" used by algorithms
to access container elements.

- Concept of an Iterator: Explain iterators as smart pointers that can traverse
  a container.
- Common Iterator Functions: Introduce `begin()` and `end()` member functions
  provided by containers like `std::vector`.
  - `begin()`: Points to the first element.
  - `end()`: Points to one past the last element (the end sentinel).
- Range-Based Loops (Review/Reinforcement): Connect iterators back to
  range-based for loops (for (auto element : container)) as a simple syntax
  that uses iterators internally.
- `cbegin()` and `cend()`: Introduce constant iterators for read-only access.

## Basic Non-Modifying Algorithms

Start with algorithms that read data but do not change the container's contents
or size.

- `std::for_each`: A simple algorithm to apply a function or lambda to every
  element in a range.
- `std::count` / `std::count_if`: Counting occurrences of a specific value or
  elements matching a specific condition (predicate).
- `std::find` / `std::find_if`: Locating the first occurrence of a value or an
  element matching a condition, returning an iterator to that element or
  `end()` if not found.
- `std::all_of` / `std::any_of` / `std::none_of`: Checking if all, any, or none
  of the elements in a range meet a certain condition.

## Basic Modifying Algorithms

Next, introduce algorithms that change the order or values of the elements
within the container.

- `std::sort`: The foundational sorting algorithm for efficient ordering of
  elements.
- `std::reverse`: Reversing the order of elements in a range.
- `std::transform`: Applying a function to every element and storing the result
  elsewhere (often in a different vector).
- `std::replace`: Replacing all occurrences of one value with another.
