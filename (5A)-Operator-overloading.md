[Operator overloading](geeksforgeeks.org/cpp/operator-overloading-cpp/) is a powerful feature of classes and a key part of making user-defined types behave like built-in types. This section focuses on enabling user-defined classes to use standard C++ operators (like `+`, `-`, `<<`, `>>`) in an intuitive and familiar way.

# Fundamentals and Syntax

The idea of operator overloading is to define what happens when we try to use an operator with our class. For example, imagine we have defined a class called `Image`, whose purpose is to store a picture (a 2D array of pixel values). We might want to *add* two images. We can do that using a regular function, which would look like this:
```cpp
Image im1, im2;
...
Image sum = add_images (im1, im2);
```
This is fine, but we can write more expressive code using [operator overloading](geeksforgeeks.org/cpp/operator-overloading-cpp/):
```cpp
Image sum = im1 + im2;
```
We have in fact already been using overloaded operators:
```cpp
std::ifstream infile (filename);
if (!infile)    // <- this uses an overload of the logical negation operator
  throw std::runtime_error ("...");

int var;
infile >> var;  // <- this uses an overload of the stream extraction operator

std::vector<int> v (10);
v[0] = var;     // this uses an overload of the subscript operator
```

We have also already seen the declaration of one such operator: the [copy assignment operator]((4B)-Basics-of-Object-Oriented-Programming:-classes#the-copy-assignment-operator), which defines what happens when we try to copy an instance of one class into another instance of the same class (though as already mentioned, you should rarely need to define it yourself):
```cpp
Image in = load_image (...);
Image out;

...

out = in;     // <- this uses the copy assignment operator!
```

C++ allows us to define the behaviour of most operators for our own classes: 
- arithmetic operators: `+`, `-`, `*`, `/`, `%`, `+=`, `-=`, `*=`, `/=`, `%=`, `++`, `--`
- comparison operators: `=`, `==`, `!=`, `>`, `>=`, `<`, `<=`, `!`
- bracket operators: `()`, `[]`
- stream operators: `<<`, `>>`
- bitwise operators: `&`, `|`, `^`, `&=`, `|=`, `<<`, `>>`, `~`
- pointer operators: `*`, `->`

> [!NOTE]
> There are a few operators that cannot be overloaded: `::`, `.` , `.*`, `?:`

## How does this work?

The idea of redefining the meaning of operators might seem a bit confusing at first. In essence, when the compiler encounters an operator, it will effectively replace it with a *function call*. What that function call looks like depends on the nature of the operator: [unary, binary or N-ary](https://www.geeksforgeeks.org/c/difference-between-unary-and-binary-operators/).

### Unary operators

*Unary* operators are so-called because they operate on a single *operand*: they only take a single argument. Examples of unary operators include (using an `int` as an example):
```cpp
int x;

-x;    // <- when used as the negation operator
!x;    // <- true is x is zero
++x;
x++;
*x;    // <- when used as the pointer dereference operator
&x;    // <- when used as the address-of operator
```
There are a few things to note:
- Some operators have different meanings depending on the context. 
  - For example, the `-` operator can be used as the *unary* negation operator (`-x`), or as the *binary* subtraction operator (`x-y`). 
  - Similarly, the `*` operator can be used as the *unary* dereference operator (`*x`), or as the *binary* multiplication operator (`x*y`).
- There is a difference between an operator that expects its argument on the left-hand side (e.g. `x++`, the *postfix increment* operator) or on the right-hand side (e.g. `++x`, the *prefix increment* operator): these are actually considered different operations!

When the compiler encounters such an operator in use, it will internally replace it with the equivalent function call. For example, `!x` might be replaced with `is_false(x)`, which has exactly the same effect. 

In fact, we could define such an operator as a standalone, non-member function, e.g.:
```cpp
bool is_false (const MyClass& obj);
```
*or* as a class member function or *method*:
```
class Myclass {
  public: 
    ...
    bool is_false() const; 
    ...
};
```
Operator overloading can work with both variants (though the function *name* will have to match the expected naming convention for operators &ndash; more on that below). This means a call to `!x` might be replaced with `is_false(x)` (if we defined our negation operator using a standalone non-member function) or `x.is_false()` (if we defined our operator as a member function).


### Binary operators

*Binary* operators are so-called because they operate on two operands: left-hand side (RHS) and right-hand side (RHS). The operator sits *between* the operands. Examples of binary operators include:
```
int x, y;

x+y;     // <- addition operator
x/y;     // <- division operator
x += y;  // <- addition assignment operator
x == y;  // <- equality operator
x <= y;  // <- less than or equal to operator
...

std::string txt ("hello");
txt += " world";  // <- string concatenation assignment operator
```
Note that the two operands won't necessarily be of the same *type*:
```
Image im;
double value;

im+value;     // <- im & value are completely different types!
im == value;  // <- but such operations can still be defined
...


std::vector<double> v (10);
v[3];              // <- subscript operator can also be considered binary!

std::cout << v;    // <- IO stream insertion operator
std::cin >> txt;   // <- IO stream extraction operator
...
```
As before, when the compiler encounters one of these operators in use, it will replace it with the equivalent function. For example, if we declare two instances `obj1` and `obj2` of a class `MyClass`, and we write `obj1 + obj2`, the compiler might replace it with a function call such as `add(obj1, obj2)` (if declared as a standard non-member function) or `obj1.add (obj2)` (if declared as a member function / method). 

### N-ary operators

These operators are so-called because they accept an arbitrary number of arguments. There is only one such operator that we need to know about: the [function call operator](https://www.geeksforgeeks.org/cpp/overloading-of-function-call-operator-in-cpp/), which allows us to use our class *as if it was a function*. 

For example, if we had declared a class `Matrix` to represent 2D arrays of numbers, and wanted to access its elements, we would find the subscript operator too limiting (it only accepts a single argument). But we could instead use the function call operator, which allows us to write:
```cpp
Matrix M;

M(0,0) = 1.21;
M(2,1) = -0.234;
result = M(1,1) + 10.0;
...
```
Again, when the compiler encounters the use of this operator, it will replace it with the equivalent member function / method, for example `M.get(0,0);` (note that the function call operator *must* declared as a member function).

> [!NOTE]
> Technically, the ternary operator `?:` ([introduced in an earlier session]((1B)-Variables,-data-types,-and-control-flow#the-ternary-operator)) is also an N-ary operator &ndash; but since it can't be overloaded, it won't be discussed any further here.


### Why bother with operator overloading?

The ability to define your own operators brings distinct benefits:

#### More expressive code

Imagine we need to update an existing matrix by adding to it the product of two other matrices of the same size. To illustrate, we have matrices $M$, $A$ & $B$, all already allocated to the same size and initialised with their intended contents. We need to perform this operation:
$$
M(i,j) = M(i,j) + A(i,j) * B(i,j)
$$

If we have the right functions and methods available in our `Matrix` class, we could write this as:
```cpp
Matrix M, A, B; 

...

M.add_inplace (multiply (A,B));
```
This is fine, but with operator overloading, we could write this in a much more expressive way:
```cpp
M += A*B;
```

#### Access to certain standard operations

There are some operations that require classes to have the relevant operations defined. Of note, IO stream operations rely on the `<<` & `>>` operators, and we will only be able to use them directly if these are defined for our class.

Another example is the ability to use our class as an element in a `std::vector`: certain operations will only be possible if our class has a usable [copy assignment operator]((4B)-Basics-of-Object-Oriented-Programming:-classes#the-copy-assignment-operator) (again, this is rarely a concern as long as you rely on well-defined standard types).

#### Compatibility with STL algorithms and other template functions

Certain algorithms rely on the availability of the relevant operators. For example, `std::sort()` relies on the availability of the less-than operator (`<`) (though there are ways around this). Other algorithms such as `std::find()` rely on the availability of the equality operator (`==`).

We may also use external libraries that provide template functions (or we may have defined our own template functions) that expect the objects provided as arguments to have certain operators defined. We will cover [templates]((6A)-Template-programming:-function-templates) soon, but just to give you an idea: if we had a template function to compute the mean of an array, that function might expect the array provided to have a usable subscript operator (`[]`).

## How is this done in C++?

The C++ standard introduces special names for these functions, which all start with `operator` followed by the operator itself. Operators can often be declared as standalone functions, or as class members (there are different restrictions for different operators). 

To illustrate, imagine we have a class `MyClass`, which has a method `ready()` to determine whether the class has been properly initialised and is ready for use:
```cpp
class MyClass {
  public:
    ...
    bool ready() const { return m_initialised; }
  private:
    bool m_initialised;
};
```

### Defining an operator as a standalone function

We can define the logical negation operator as a standalone non-member function using this special syntax:
```cpp
bool operator! (const MyClass& obj)
{
  return !obj.ready();
}
```
Here, the name of function call is `operator!`, which is a special form that the compiler will recognise as providing an implementation of the *logical negation* operator for objects of type `MyClass`. This also relies on [function overloading]((2A)-Functions#function-overloading), which allows us to write as many variants of the `operator!()` function as we need, *provided* they all have distinct argument types.

This allows use to write constructs such as:
```cpp
MyClass M (...);
...
if (!M)
  throw std::runtime_error ("failed to initialise!");
...
```
which looks very similar to the way we [check whether our file has been opened]((3A)-Working-with-files,-command-line-arguments,-and-error-handling#checking-for-errors)!

> [!NOTE]
> This is a very superficial, cosmetic change: we could just as easily have written `if (!M.ready())` with the same effect.

> [!IMPORTANT]
> When declaring an operator as a standalone function, it is important to remember that it is *not* a member of the class, and will have no privileged access to its private attributes. This approach is therefore only feasible if the class exposes sufficient functionality for the operator to perform its task. 
>
> For example, if we had not defined the method `ready()`, it would not have been possible for our standalone operator to determine whether the class was indeed ready to use.
>
> There is a way around this: [`friend` functions](#friend-functions), which we will cover shortly.


### Defining an operator as a method

We can also define the same operator as a class member function or method. In fact, this is generally the recommended approach:
```cpp
class MyClass {
  public:
    ...
    bool operator! () const { return !m_initialised; }
  private:
    int m_initialised;
};
```
Note that in this case, we do not need to provide an argument to the method: it is already a member of the class, and therefore already has access to the relevant instance's members. 

Note also that in contrast to the standalone case, the method is a class member and has access to private attributes. This means declaring operators as methods will typically be more flexible, allowing us to perform operations that might not be possible using our class's public interface. In the example above, the `operator!` method has access to the *private* attribute `m_initialised`, and so does not require a separate public `is_ready()` method.

# Overloading the subscript operator

TODO


## General rules for operator overloading

As we saw above, there are two ways we can declare operators: as standalone non-member functions, or as member functions (aka *methods*). But which approach should be used in any given context? This will depend on the specific operator and the type of its operands. 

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

# Overloading the stream operators

## The stream insertion operator (`<<`)

The stream insertion operator (`<<`) is often overloaded as it can be used to output a formatted version of our class. This can be useful for debugging and other purposes.

It is a *binary operator*, as there are two operands: the stream and the object being inserted. The object to be fed into the stream is on the *right-hand side* of the operator. This means this operator cannot be a member function of our class &ndash; but we also can't simply add it as a member of the stream class!

This operator is therefore best written as a *standalone function*, which overloads the stream insertion operator. For a class called `MyClass`, this is what it will typically looks like:
```cpp
std::ostream& operator<< (std::ostream& stream, const MyClass& obj);
```
As before, this looks like a regular function, but with the special name `operator<<`. It takes two arguments:

- the stream object (as a non-`const` reference)
  - we use the `std::ostream` class, which is the *base class* for all *output* streams (this will make more sense when we cover inheritance).
  - we take a non-`const` reference since pushing data into the stream is clearly a *modifying* operation.
- the object to be inserted (typically as a `const` reference)
  - here, we use our `MyClass` class to illustrate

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
