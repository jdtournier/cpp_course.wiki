# Arrays and Standard Library containers
### Week 2, session 2

# Containers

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
> [!TIP]
> You will learn about the `if` statement further down.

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


