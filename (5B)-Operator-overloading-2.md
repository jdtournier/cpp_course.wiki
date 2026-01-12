# General rules for operator overloading

As we saw in the previous session, there are two ways we can declare operators: as standalone non-member functions, or as member functions (aka *methods*). But which approach should be used in any given context? This will depend on the specific operator and the type of its operands. 

Some operators can *only* be declared as class members:
- assignment `=`
- subscript `[]`
- function call `()`
- pointer member access `->`

Other operators can be declared as either standalone functions or class members, while others can only be declared as standalone functions. It can be difficult to figure out which is best, but in general:
- *unary* operators will be declared as class members
- *binary* operators:
  - will often be declared as standalone functions if they do not modify either operand and/or there is some symmetry to the operation. For example, `a*b` should not modify either `a` or `b`, and the operation is symmetric between `a` & `b` &ndash; it is therefore best declared *outside* the class (if possible).
  - will often be declared as methods (class members) if they modify the LHS operand. For example, `a+=b` will modify the LHS operand (`a`), and is therefore best declared as a class member.
  - can only be declared as standalone functions if the LHS operand is of a different type. The main example here is the stream insertion and extraction operators (e.g. `std::cout << x`), since the LHS is of class `std::ostream` (or `std::istream` for the stream extraction operator).

In some cases, operators will require access to private class members, and the public methods that would be required to allow it to work cannot or should not be added to the class interface. There are two ways to deal with this: declare the operator as a class member (if possible), or declare the operator as a [`friend` function](#friend-function).

As a general rule, operators should retain their original meaning to avoid confusion for other developers. If your class overloads the addition operator, its action should make sense as an addition!

> [!TIP]
> Operator overloading should be used sparingly, and only where it makes sense and helps other parts of the code to be cleaner and more expressive.

- The Insertion Operator (`<<`):
  - Overloading `operator<<` for output (e.g., printing an object to `std::cout`).
  - Necessity of implementing it as a non-member friend function (since the left operand is `std::ostream&`).
  - Returning a reference to `std::ostream` to allow for chaining (e.g., `cout << obj1 << obj2;`).

- The Extraction Operator (`>>`):
  - Overloading `operator>>` for input (e.g., reading data from `std::cin` into an object).
  - Implementing it as a non-member `friend` function.
  - Returning a reference to `std::istream` for chaining.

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



This can be used to good effect to write *predicate functions* to use with STL algorithms. For example, imagine we need to sort a list of numbers according to their absolute distance to some value `target`, which we can only know at runtime. We would need to provide a  

---

---

# Operator overloading

C++ allows us to specify the action of the different operators for our classes

Most standard C++ operators can be overloaded:
- `!`, `+`, `-`, `*`, `/`, `%`, `++`, `--`, `=`, `==`, `<`, `>`, `<<`, `>>`, `()`, `[]`, ...
Different operators need to be defined differently depending on whether they are [*unary* or *binary* operators](https://www.geeksforgeeks.org/difference-between-unary-and-binary-operators/)
- i.e. whether act on one or two operands



# Overloading the insertion operator



# Overloading the subscript operator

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
