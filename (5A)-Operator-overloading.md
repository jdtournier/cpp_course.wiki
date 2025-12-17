Operator Overloading is a powerful feature of classes and a key part of making user-defined types behave like built-in types.  This section focuses on enabling user-defined classes to use standard C++ operators (like +, -, <<, >>) in an intuitive and familiar way.

# Fundamentals and Syntax

- Concept and Purpose: Defining new behaviour for existing operators when applied to objects of a user-defined class.
  - Goal: To achieve syntactic sugar and create more readable, intuitive code (e.g., `Vector v3 = v1 + v2;`).

- Syntax: Using the `operator` keyword followed by the operator symbol (e.g., `operator+`, `operator<<`).

- Operators that Cannot be Overloaded: Briefly mention the operators that are forbidden (e.g., `::`, `.` , `.*`, `?:`).

- Rules for Overloading: Discussing limitations, such as maintaining the operator's original arity (unary vs. binary) and precedence.


# Implementing Binary Operators

- Member Function Overloading: Defining binary operators (like `+`, `-`, `*`) as member functions of the class.
  - The left-hand operand is the object itself (`*this`).
  - The right-hand operand is passed as an argument.
  - Returning a new object of the class type to support chaining.

- Non-Member Function Overloading (Friend Functions): 
  - Understanding when an operator must be implemented as a non-member function
    (often when the left-hand operand is not an object of the class, like with
    `cout << object`).
  - Introduction to `friend` functions to grant non-member functions access to the private and protected members of the class.

# Overloading Stream Operators (`<<` and `>>`)

- The Insertion Operator (`<<`):
  - Overloading `operator<<` for output (e.g., printing an object to `std::cout`).
  - Necessity of implementing it as a non-member friend function (since the left operand is `std::ostream&`).
  - Returning a reference to `std::ostream` to allow for chaining (e.g., `cout << obj1 << obj2;`).

- The Extraction Operator (`>>`):
  - Overloading `operator>>` for input (e.g., reading data from `std::cin` into an object).
  - Implementing it as a non-member `friend` function.
  - Returning a reference to `std::istream` for chaining.


# Overloading Unary and Assignment Operators

- Unary Operators: Overloading operators like prefix/postfix increment (`++`) and decrement (`--`).
- Distinguishing the syntax for prefix (`operator++()`) and postfix (`operator++(int)`).

- Assignment Operator (`=`):
  - Understanding the compiler-generated assignment operator.
  - The need for deep copying when class members involve dynamically allocated memory (connecting back to destructors and the Rule of Three/Five).
  - Implementing a robust assignment operator to handle self-assignment (e.g., `obj1 = obj1;`).

# Overloading Comparison Operators

- Overloading relational operators (e.g., `==`, `!=`, `<`, `>`).
- Implementing `==` and deriving other operators (like `!=`) from it to minimize duplicate code.

# Overloading the subscript and parenthesis operators

- Useful to access elements of a container
  - demonstrate using an Image class
- subscript operator can only use a single argument (index) (though this has
  been relaxed in C++23)
- parenthesis operator can be used to implement function objects
  - useful for use with STL algorithms, for example


---

---

# Operator overloading

C++ allows us to specify the action of the different operators for our classes

Most standard C++ operators can be overloaded:
- `!`, `+`, `-`, `*`, `/`, `%`, `++`, `--`, `=`, `==`, `<`, `>`, `<<`, `>>`, `()`, `[]`, ...
- we have already used overloaded operators:

```cpp
std::ifstream infile (filename);
if (`!`infile) 
  ...
std::string var;
infile `>>` var;
```

Different operators need to be defined differently depending on whether they are [*unary* or *binary* operators](https://www.geeksforgeeks.org/difference-between-unary-and-binary-operators/)
- i.e. whether act on one or two operands



# Overloading the insertion operator

Another operator that is often overloaded in C++ is the stream insertion operator (`<<`)
- this can be useful for debugging and other purposes

This differs from the bracket and subscript operators because it is a *binary operator*
- there are two operands: the stream and the object being inserted
- the operator sits *between* the operands

The object to be fed into the stream is on the *right-hand side* of the operator
- this means this operator cannot be a member function of our class
- ... but we also can't simply add it as a member of the stream class!

This operator is therefore best written as an *independent function*
- this is also true for many of the other binary operators

We need to declare a function outside the scope of either class, which overloads the stream insertion operator. This is what it typically looks like:
```cpp
std::ostream& operator<< (std::ostream& stream, const Image& image);
```
As before, this looks like a regular function, but with the special name `operator<<`. It takes two arguments:

- the stream object (as a non-`const` reference)
  - we use the `std::ostream` class, which is the *base class* for all output streams (this will make more sense when we cover inheritance)
  - we take a non-`const` reference since pushing data into the stream is clearly a modifying operation
- the object to the inserted (typically as a `const` reference)
  - here, we use our `Image` class to illustrate

It returns a *reference* to the stream that was originally provided as the first argument

This allows insertion statements to be daisy-chained, by evaluating left-to-right:
```cpp
 stream << "Image is " << image  << "\n";
╰─────────────────────╯
           ⇓
        stream         << image << "\n";
       ╰───────────────────────╯
                   ⇓
                stream        << "\n";
```

## Overloading the insertion operator

What about the implementation of our insertion operator?

Here is what we might do for the `Image` class:
```cpp
std::ostream& operator<< (std::ostream& stream, const Image& image)
{
  stream << "Image of size " << image.width() << "x" << image.height();
  return stream;
}
```

Which we can then use in our own code:
```
  ...
  std::cout << image << "\n";
  ...
```

# Friend functions

In the previous example, it was possible to define an independent function for the
insertion operator because we only needed to access public `const` methods of
the class

... but what if we needed access to *private* members?

If necessary, a function (or class) can be declared as a `friend`:
```cpp
class Image {
  public:
    ...
    friend std::ostream& operator<< (std::ostream& stream, const Image& image);
};
```
This is done by:
- placing the declaration within the scope of the class
- using the `friend` keyword at the front of the declaration
- the full definition still remains outside of the class

&rArr; This function will now be able to access private members of our `Image` class

It is fairly common to declare the insertion and extraction operators as
`friend` because:
- they cannot be explicit members of the class
- they often need access to private members

In our case, there is no need to declare the insertion operator as `friend`
- we can do everything we need using public methods
- ... but if we needed to, this is the recommended way to do it

When should you declare a function or class as a `friend`?
- there is no simple rule...
- the [C++ FAQ
  states](https://isocpp.org/wiki/faq/friends#member-vs-friend-fns): *"Use a
member when you can, and a `friend` when you have to"*



# Overloading the subscript operator

Another commonly-overloaded operator is the [subscript (square brackets) operator (`[]`)](https://www.learncpp.com/cpp-tutorial/overloading-the-subscript-operator/). This time however, the operator can only take a single argument
- Note: [C++23 relaxes this restriction to allow multidimensional subscripting](https://www.sandordargo.com/blog/2023/08/09/cpp23-multidimensional-subscription-operator).

The syntax is otherwise identical to the bracket operator
- Let's illustrate by overloading the subscript operator for our `Dataset` class

We declare it in the same way as the bracket operator
- but with the special name `operator[]` and a single argument

```cpp
class Dataset {
  public:
    ...
    Image&       operator[] (int n)       { return m_slices[n]; }
    const Image& operator[] (int n) const { return m_slices[n]; }
    ...
};
```
<br>

> ▶️ add a subscript operator to the `Dataset` class, and use it in your own code. Remove the now-redundant `.get()` method

<br>


# Overloading the bracket operator

[Overloading the bracket operator](https://www.learncpp.com/cpp-tutorial/overloading-the-parenthesis-operator/) allows us to use our class almost like a function:
```cpp
Image image;

// use the bracket operator as a getter method:
std::cout << "value at (12,21) = " << image(12,21) << "\n";

// ... or use it as a setter method:
image(12,21) = 1023;
```
By overloading the bracket operator, we can replace our `.get()` & `.set()` method with a simpler and more intuitive syntax

The bracket operator is allowed to take any number of arguments
- you can even have multiple overloads, each with different numbers of arguments in the same class!
- in our case, we just need it to take 2 arguments: the coordinates of the desired pixel 

To overload this operator, we declare it like any other method
- but with the special name `operator()`
- to be able to modify the intensities values, we need to return a *reference* to the pixel intensity
- to use our class in a `const` context, we need to provide both a `const` *and* a non-`const` version 

```cpp
class Image {
  public:
    ...
    int&       operator() (int x, int y)       { return m_data[x + m_dim[0]*y]; }
    const int& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
};
```
The method name is specified as `operator()`

Both methods return a *reference* to the pixel intensity
- technically, the `const` version could just return the value itself, since an `int` is a small object

Returning a *reference* to the pixel intensity allows the invoking code to modify that value:
```cpp
  Image image;
  ...
  image(12,21) = 1021;
```
The `const` version returns a `const` reference
- otherwise this method could not be considered `const`

Both methods otherwise do exactly the same thing!
- the only difference is whether the reference returned is `const`

However, there will be cases where the two versions work slightly differently

Why do we need two almost identical `const` and non-`const` versions?
- When we pass our class to a function as a `const` value or reference, that function can *only* use `const` methods of our class
  - otherwise the compiler can't guarantee that the class won't be modified!
- In a context where our class is not `const`, the compiler will use the non-`const` version

# Why `const` and non-`const`?

Consider this simple function to find the maximum intensity in the image:

```cpp
int max (const Image& image) 
{
  int maxval = `image(0,0)`;
  for (int y = 0; y < image.height(); y++)
    for (int x = 0; x < image.width(); x++)
      maxval = std::max (maxval, `image(x,y)`);
  return maxval;
}
```

This can only work if a `const` version of `Image::operator()` is available
- this is because the `image` argument should not be modified, and is provided as a `const` reference
- the `image` object is `const` within the context of this function &ndash; it cannot be modified

&rArr; only `const` methods of `image` can be used in this function

Consider this simple function to add a constant intensity to the image:

```cpp
void add (Image& image, int val) 
{
  for (int y = 0; y < image.height(); y++)
    for (int x = 0; x < image.width(); x++)
      `image(x,y)` += val; 
}
```

This can only work if a non-`const` version of `Image::operator()` is available
- the `image` object needs to be modified &ndash; we are adding to the intensities. 
- it therefore cannot be passed as a `const` argument
- note that it does need to be provided as a (modifiable) reference since we want to change the intensity values in the original image

&rArr; In this case, the non-`const` version will be used

<br>

> ▶️ exercise

<br>


# Exercise

```
class Image {
  public:
    ...
    int&       operator() (int x, int y)       { return m_data[x + m_dim[0]*y]; }
    const int& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
};
```

.explain-bottom[
Exercise: add overloaded bracket operators to your own `Image` class, and
modify your code to display the first image slice.

<br>You can then remove your `.get()` & `.set()` methods

---

**In `image.h`:**
```
class Image {
  public:
    ...
*   int&       operator() (int x, int y)       { return m_data[x + m_dim[0]*y]; }
*   const int& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
    ...
};
```

**In `fmri.cpp`:**
```
void run (std::vector<std::string>& args)
{
  ...
  Dataset data ({ args.begin()+2, args.end() });
  ...
* TG::imshow (data.get(0), 0, 4000);
  ...
}
```

---

**In `dataset.cpp`:**
```
std::vector<int> Dataset::get_timecourse (int x, int y) const
{
  std::vector<int> vals (size());
  for (unsigned int n = 0; n < size(); ++n)
*   vals[n] = m_slices[n](x,y);
  return vals;
}
```

---

# Expected output

![:scale 100%](images/fmri3.png)

--

That image is a bit too small...
- thankfully, the `terminal_graphics` library provides a convenience function
  to upscale an image: 
  `TG::magnify (image, scale_factor)`

---

**In `fmri.cpp`:**
```
void run (std::vector<std::string>& args)
{
  ...
  Dataset data ({ args.begin()+2, args.end() });
  ...
  TG::imshow (`TG::magnify (data.get(0), 4)`, 0, 4000);

  ...
}
```

---

# Expected output

.center[
![:scale 90%](images/fmri4.png)
]



---
name: overload_subscript

---
class: section

# Exercises

---

# Exercise

- add an insertion operator for the `Image` class

- add an insertion operator for the `Dataset` class
  - this should provide information about each image in the dataset
  - ... using the `Image` class insertion operator!

- use your `Dataset` insertion operator in the `run()` function 
  - only use it when in verbose mode &ndash; this might be useful for debugging!


---

**In `image.h`:**
```
...
*#include <iostream>

...

*inline std::ostream& operator<< (std::ostream& out, const Image& image)
*{
* out << "Image of size " << image.width() << "x" << image.height();
* return out;
*}
```

**In `dataset.h`:**
```
*inline std::ostream& operator<< (std::ostream& out, const Dataset& data)
*{
* out << "Data set with " << data.size() << " images:\n";
* for (unsigned int n = 0; n < data.size(); ++n)
*   out << "  image " << n << ": " << data[n] << "\n";
* return out;
*}
```

---

**In `fmri.cpp`:**
```
  ...
  Dataset data ({ args.begin()+2, args.end() });
* std::cerr << data << "\n";
  ...
```

---
class: section

# Completing the fMRI project

---

# Final touches

We now have all the machinery in place to finish the project
- an `Image` class to represent a single slice of data
- the ability to display an image on the terminal
- a `Dataset` class to represent a set of images as a time series
- the ability to extract the time course for the image intensity for a given
  pixel
- the ability to load the task time course

All that remains to be done is to compute the correlation coefficient and
display!

---

# Exercises

- Add a function to compute the correlation coefficient between the signal 
  and the task time courses
  - report the value of the correlation coefficient for the pixel of interest
    on the terminal

- Add a different function to compute the image of correlation coefficients for
  every pixel in the image, and diplay this image on the terminal
  - use your previous function to compute a single correlation coefficient
  - hint: you will need to rescale your correlation coefficient values (which
    range from -1 &rarr; 1) to allow them to be stored as integers with minimal
   loss of precision (for example, multiply them by 1000 and round to nearest)

- Modify your program so that:
  - by default, it computes the image of correlation coefficients and displays
    it on the terminal
  - when provided with the `-p x y` option, it display only the signal time
    course and corresponding correlation coefficient for that pixel
