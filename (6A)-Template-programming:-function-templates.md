# ⚠️ UNDER CONSTRUCTION ⚠️

---

---

This section teaches the concept of generic programming, enabling the creation of functions and classes that operate on data of any type.

# What problem are template functions addressing?

There are many cases where we may find ourselves writing the same function twice to handle the exact same operation for a different data type. For example, we may have written a function to compute the mean of a vector of `int`:
```cpp
double compute_mean (const std::vector<int>& data) 
{
  double sum = 0.0;
  for (const auto& x : data)
    sum += x;
  return sum / data.size();
}
```
But what if we had a vector of `float`, and we needed to compute the mean of that? We could overload the function to handle this case: 
```cpp
double compute_mean (const std::vector<float>& data) 
{
  double sum = 0.0;
  for (const auto& x : data)
    sum += x;
  return sum / data.size();
}
```
But note that the definition is identical to the version for `int`, different only in the type of the vector elements specified in the declaration! This feels like needless code duplication. And what if we were now presented with a vector of `double`, or `unsigned int`, or `short int`, ...? Also what if we found a subtle bug in one of these functions? We would have to fix the bugs and duplicate the fix for all the other versions too! This is bad for code re-use, and bad for code maintainability.

Thankfully, C++ allows [generic programming](https://en.wikipedia.org/wiki/Generic_programming), which we can use to write a single *generic* implementation of our function by declaring it as a [function template](https://www.geeksforgeeks.org/cpp/templates-cpp/). This allows us to provide a *blueprint* for what the function should do. When we need to use the function, the compiler will work out what type we need this function for, substitute it into our code, and compile that version. This allows us to write a generic function once and re-use it in different contexts. 

You have in fact already been using template functions throughout this course. This includes [STL algorithms]((2B)-Arrays-and-Standard-Library-containers#introducing-stl-algorithms), such as `std::min()`, `std::max()`, `std::format()`, `std::sort()`, `std::distance()`, etc., as well as other libraries like the [terminal_graphics library](https://github.com/jdtournier/terminal_graphics): `termvix::figure().plot()`, `termviz::imshow()`. 


## Declaring a template function

Let's illustrate the concept by declaring our `compute_mean()` function as a template:
```cpp
template <typename X> double compute_mean (const std::vector<X>& data) 
{
  double sum = 0.0;
  for (const auto& x : data)
    sum += x;
  return sum / data.size();
}
```
In the above:
- The `template` keyword signals that the following declaration is a template. 
- This is followed by a comma-separated list of template arguments and/or parameters (more on that later), enclosed within angled brackets (`<>`). 
  - Within this list, we declare that the label `X` corresponds to a generic type of variable, which we can then use within our function declaration and definition. 
  - At this point, we do not know what actual type `X` will be: this will be specified later when we use the function.

In our example, we have specified in the argument list that `X` will be the type of the vector elements provided in the `data` vector.

We can then use the function as before, for *any type* (within reason...):
```cpp
std::vector<int> vi (...);
std::vector<float> vf (...);
std::vector<double> vd (...);
...
std::cout << "mean of vi = " << compute_mean (vi) << "\n";
std::cout << "mean of vf = " << compute_mean (vf) << "\n";
std::cout << "mean of vd = " << compute_mean (vd) << "\n";
```

## How does this work?

When the compiler encounters this line:
```cpp
std::cout << "mean of vi = " << compute_mean (vi) << "\n";
```
It will look up the *types* of all the arguments we actually provided to the function, and note that the `data` argument it's has been provided with on this line is of type `std::vector<int>`. This matches the previously-declared template function, since `X` can be substituted for `int`:
```cpp
template <typename X> double compute_mean (const std::vector<X>& data);
```
The compiler can now actually compile the function:
```cpp
double compute_mean (const std::vector<int>& data);
```
And similarly for the other types. 


## Where should the template function definition be placed?

When using templates, there are a few issues to watch out for:
- The compiler won't actually produce any code until the type is known. All it can do when encountering the definition is make sure the *syntax* is correct.
- The type will only be known at the point where the function is used. This is normally in a different file from the declaration. For example, `compute_mean()` might declared in the `stats.h` header file, but used in `compute_mean.cpp`.

The compiler can only produce the required code if it has access to the full *definition* at the point where the function is used, when the required type is known. For this reason, we will typically place the full definition *in the header file*, alongside the declaration. There is no point including it in a separate `.cpp` file: the compiler won't generate any code until the type is specified anyway, and the definition won't be available when compiling other `cpp` files! This is *different from regular functions*.


To illustrate the problem, imagine we declare our template function in `stats.h`:
```cpp
template <typename X> double compute_mean (const std::vector<X>& data);
```
... we *define* it in `stats.cpp`:
```cpp
template <typename X> double compute_mean (const std::vector<X>& data)
{
  double sum = 0.0;
  for (const auto& x : data)
    sum += x;
  return sum / data.size();
}
template <typename T>
std::vector<float> rescale (const std::vector<T>& task, T min, T max);
```
... and we use it in `compute_mean.cpp`:
```cpp
std::vector<int> patient_data; 
...
auto mean_value = compute_mean (patient_data); 
```
When we invoke our `build` command (or any other C++ build system) to build our project, it will perform the following actions:
- Compile `task.cpp`:
  - but no code will be produced for *any* version of `compute_mean()`: the compiler doesn't know which type might be requested elsewhere!
- Compile `compute_mean.cpp`:
  - but no definition will be available for the desired `compute_mean<int>()` version!
  - the compiler would nonetheless assume that a version of `compute_mean<int>()` exists as it might have been produced elsewhere.
  - the output file `compute_mean.o` would mention that the function `compute_mean<int>()` is being used.
- Link `compute_mean.o`, `stats.o`, etc.:
  - but there is no implementation of the function `compute_mean<int>()` in any of the object files!
  - this will produce an *unresolved symbol* error.

> [!IMPORTANT]
> For this reason, **the definition of a template function should be included in the header file**!
> - *not* in the `.cpp` file.
> - the function will implicitly be marked `inline` to prevent the multiple symbol problem when linking.

<br>

> ▶️ Go back to your `compute_mean` project, and convert the `compute_mean()` and `compute_stddev()` functions to template functions, making any additional modifications required as appropriate.
>
> **[Click here to access the initial project files](../tree/main/examples/6A/process_patient_data/)**
>
> *[🔍 check your answer](../tree/6A_compute_mean_template_functions/examples/6A/process_patient_data/) (or check the [diff](../commit/6A_compute_mean_template_functions))*

<br>

# Multiple arguments for template functions

There can be more than a single template argument

--

For example, this function allows one vector to be added to another, with the
results stored in-place in the first vector &ndash; even if
the types differ:
```
template <`typename A, typename B`>
void add_in_place (std::vector<`A`>& vecA, const std::vector<`B`>&  vecB)
{
  if (vecA.size() != vecB.size())
   throw std::runtime_error ("vector size must be the same");

  for (unsigned int n = 0; n < vecA.size(); ++n)
    vecA[n] += vecB[n];
}
```

---

# Template argument deduction

Note that issues can occur due to template argument deduction, when the types
provided don't match where they should. 

For example, there can be issue with our `rescale()` function when the type deduced
by the compiler for the `min` & `max` limits doesn't match the type for the
elements of the vector.

Consider this example:
```
std::vector<short unsigned int> task; 
...
auto task_rescaled = rescale (task, 0, 1000);
```
This will produced an error because the arguments `0` & `1000` are deduced as being
of type `int`, but the type of the vector elements is declared as `short
unsigned int`
- according to our declaration, these should all be the same type (`T`)
- the compiler can't work out which type to use for `T`!

The full compiler error is shown on the next slide

---

# Compiler error due to template argument 

```
fmri.cpp: In function ‘void run(std::vector<std::__cxx11::basic_string<char> >&)’:
fmri.cpp:67:23: error: no matching function for call to ‘rescale(std::vector<short unsigned int>&, int, int)’
   67 |   auto task_rescaled = rescale (task, 0, 1000);
      |               ~~~~~~~~^~~~~~~~~~~~~~
In file included from fmri.cpp:13:
task.h:9:20: note: candidate: ‘template<class ValueType> std::vector<float> rescale(const std::vector<ValueType>&, ValueType, ValueType)’
    9 | std::vector<float> rescale (const std::vector<ValueType>& task, ValueType min, ValueType max)
      |                    ^~~~~~~
task.h:9:20: note:   template argument deduction/substitution failed:
fmri.cpp:67:23: note:   deduced conflicting types for parameter ‘ValueType’ (‘short unsigned int’ and ‘int’)
   67 |   auto task_rescaled = rescale (task, 0, 1000);
      |                            ~~~~~~~~^~~~~~~~~~~~~~
```

---

# Exercise

A simple solution to this problem is to allow the types for the `min` & `max`
arguments to differ from the type of the vector elements. 
- modify the `rescale()` function by adding at least one more template
  parameter to its declaration, to avoid the issue mentioned in the previous
  slides.


---

# Solution

```
template <typename T`, typename C`>
std::vector<float> rescale (const std::vector<T>& task, `C` min, `C` max)
{
  std::vector<float> out (task.size());
  for (unsigned int n = 0; n < task.size(); ++n)
    out[n] = min + task[n] * (max-min);
  return out;
}
```

---
name: template_class
class: section

# Class templates in C++

---

# Limitations of our Image class

Over the last few sessions, we have come up with a useful `Image` class
- but it has its limitations

--

As written, our `Image` class is hard-coded to use `int` to store the intensity
of each pixel
- what if we wanted to use a smaller type (e.g. a 16-bit `short unsigned int`) to
  limit memory usage?
- what if we needed to store floating-point values?

--

We could:
- copy/paste our whole `Image` class
- call it `ImageFloat` instead
- change `int` to `float` where relevant

--

... but that is a *lot* of code duplication!

&rArr; let's use C++ templates instead


---

**In `image.h`:**
```

class Image {
  public:
    Image (int xdim, int ydim) :
      m_dim { xdim, ydim }, m_data (xdim*ydim, 0) { }

    Image (int xdim, int ydim, const std::vector<int>& data) :
      m_dim { xdim, ydim }, m_data (data) {
        if (static_cast<int> (m_data.size()) != m_dim[0] * m_dim[1])
          throw std::runtime_error ("dimensions don't match");
      }

    int width () const { return m_dim[0]; }
    int height () const { return m_dim[1]; }

    const int& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
    int& operator() (int x, int y) { return m_data[x + m_dim[0]*y]; }

  private:
    std::array<int,2> m_dim;
    std::vector<int> m_data;
};
```
---

**In `image.h`:**
```

class Image {
  public:
    Image (int xdim, int ydim) :
      m_dim { xdim, ydim }, m_data (xdim*ydim, 0) { }

    Image (int xdim, int ydim, const std::vector<`int`>& data) :
      m_dim { xdim, ydim }, m_data (data) {
        if (static_cast<int> (m_data.size()) != m_dim[0] * m_dim[1])
          throw std::runtime_error ("dimensions don't match");
      }

    int width () const { return m_dim[0]; }
    int height () const { return m_dim[1]; }

    const `int`& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
    `int`& operator() (int x, int y) { return m_data[x + m_dim[0]*y]; }

  private:
    std::array<int,2> m_dim;
    std::vector<`int`> m_data;
};
```

.explain-topright[
Currently, our `Image` class is hard-coded to store `int` values
]

---

**In `image.h`:**
```

class Image {
  public:
    Image (int xdim, int ydim) :
      m_dim { xdim, ydim }, m_data (xdim*ydim, 0) { }

    Image (int xdim, int ydim, const std::vector<`float`>& data) :
      m_dim { xdim, ydim }, m_data (data) {
        if (static_cast<int> (m_data.size()) != m_dim[0] * m_dim[1])
          throw std::runtime_error ("dimensions don't match");
      }

    int width () const { return m_dim[0]; }
    int height () const { return m_dim[1]; }

    const `float`& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
    `float`& operator() (int x, int y) { return m_data[x + m_dim[0]*y]; }

  private:
    std::array<int,2> m_dim;
    std::vector<`float`> m_data;
};
```

.explain-topright[
... but if we changed the *type* from `int` to `float` at the locations
highlighted, this class would work just as well for `float`!
]

---

**In `image.h`:**
```
`template <typename T>`
class Image {
  public:
    Image (int xdim, int ydim) :
      m_dim { xdim, ydim }, m_data (xdim*ydim, 0) { }

    Image (int xdim, int ydim, const std::vector<T>& data) :
      m_dim { xdim, ydim }, m_data (data) {
        if (static_cast<int> (m_data.size()) != m_dim[0] * m_dim[1])
          throw std::runtime_error ("dimensions don't match");
      }

    int width () const { return m_dim[0]; }
    int height () const { return m_dim[1]; }

    const T& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
    T& operator() (int x, int y) { return m_data[x + m_dim[0]*y]; }

  private:
    std::array<int,2> m_dim;
    std::vector<T> m_data;
};
```

.explain-topright[
Our `Image` class can readily be converted into a `template` class

<br>As with template functions, we need to use the `template` keyword to denote
the class as a *template*, and list the *arguments* this template will take
- our template accepts a single *type* argument, which will be referred to as
  `T` in our definition
]


---

**In `image.h`:**
```
template <typename T>
class Image {
  public:
    Image (int xdim, int ydim) :
      m_dim { xdim, ydim }, m_data (xdim*ydim, 0) { }

    Image (int xdim, int ydim, const std::vector<`T`>& data) :
      m_dim { xdim, ydim }, m_data (data) {
        if (static_cast<int> (m_data.size()) != m_dim[0] * m_dim[1])
          throw std::runtime_error ("dimensions don't match");
      }

    int width () const { return m_dim[0]; }
    int height () const { return m_dim[1]; }

    const `T`& operator() (int x, int y) const { return m_data[x + m_dim[0]*y]; }
    `T`& operator() (int x, int y) { return m_data[x + m_dim[0]*y]; }

  private:
    std::array<int,2> m_dim;
    std::vector<`T`> m_data;
};
```

.explain-topright[
We can now use the (as  yet unknown) type `T` where required instead of `int`
]


---

**In `image.h`:**
```
template <typename T>
class Image {
  public:
    Image (`int` xdim, `int` ydim) :
      m_dim { xdim, ydim }, m_data (xdim*ydim, 0) { }

    Image (`int` xdim, `int` ydim, const std::vector<T>& data) :
      m_dim { xdim, ydim }, m_data (data) {
        if (static_cast<int> (m_data.size()) != m_dim[0] * m_dim[1])
          throw std::runtime_error ("dimensions don't match");
      }

    `int` width () const { return m_dim[0]; }
    `int` height () const { return m_dim[1]; }

    const T& operator() (`int` x, `int` y) const { return m_data[x + m_dim[0]*y]; }
    T& operator() (`int` x, `int` y) { return m_data[x + m_dim[0]*y]; }

  private:
    std::array<`int`,2> m_dim;
    std::vector<T> m_data;
};
```

.explain-topright[
Note: we don't blindly replace every mention of `int` from the class!

<br>We only replace it where it relates to its use as the pixel intensity
]


---

# Using class templates

We can now declare instances of our class template for any desired type like this:
```
  Image<int> image (256, 256);
```
or from an existing vector of data (of matching type):
```
  std::vector<float> data;
  ...

  Image<float> image (512, 512, data);
```

--

The compiler will then substitute the desired type (`int` or `float`) instead
of `T` in the class definition, and compile the result
- as if we had manually substituted the type ourselves!

--

You'll note that we have already been using class templates since the
beginning!
- `std::vector` is a class template

---

# Where to define class templates

As with template functions, the compiler will not produce any code when
encountering a template class definition 
- it can only check our definition for correctness

--

The compiler will only generate code when the data type is known: at the point of use

--

&rArr; the full class declaration and all method definitions must be available
in the header! 
- as before, all methods are implicitly marked `inline` to prevent the multiple
  symbol problem when linking 


---

# Exercises

- Convert the `Image` class to a template class, where the template parameter
  determines the type to use for the image intensities. Modify the rest of the
  code to make use of it

- Convert the `Dataset` class to a template class, where the template parameter
  determines the type to use for the image intensities. Modify the rest of the
  code to make use of it

---

**In `image.h`:**
```
`template <typename T>`
class Image {
  public:
    Image (int xdim, int ydim) :
      m_xdim (xdim), m_ydim (ydim), m_data (xdim*ydim, 0) { }

    Image (int xdim, int ydim, const std::vector<`T`>& data) :
      m_xdim (xdim), m_ydim (ydim), m_data (data) {
        if (static_cast<int> (m_data.size()) != m_xdim * m_ydim)
          throw std::runtime_error ("dimensions don't match");
      }

    int width () const { return m_xdim; }
    int height () const { return m_ydim; }

    const `T`& operator() (int x, int y) const { return m_data[x + m_xdim*y]; }
    `T`& operator() (int x, int y) { return m_data[x + m_xdim*y]; }

  private:
    int m_xdim, m_ydim;
    std::vector<`T`> m_data;
};
```

---

**Also in `image.h`:** 
- note that the insertion operator must now also be a template

```
`template <class ValueType>`
inline std::ostream& operator<< (std::ostream& out, const `Image<ValueType>`& im)
```


**In `load_pgm.h/cpp`:**

```
`Image<int>` load_pgm (const std::string& filename);
```

**In `dataset.h`:**
```
class Dataset
{
    ...
    const `Image<int>`& operator[] (int n) const { return m_slices[n]; }
    ...

  private:
    std::vector<`Image<int>`> m_slices;
};
```

---
name: static_polymorphism

# Polymorphism

[Polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) is one of the
key feature of Object-Oriented Programming

It refers to ability to define a single *interface* with multiple
implementations
- For example, the `std::vector` class has a well-defined interface, but
  different implementations for different types

--

C++ provides several mechanisms to implement *polymorphism*:

- Compile-time polymorphim
  - function overloading
  - templates

--

- Run-time polymorphism
  - inheritance (to be covered later)

--

Our template `Image` class is an example of *compile-time polymorphism*
- and so were our overloaded `rescale()` functions
- ... and so is our *templated* `rescale()` function

---

# Exercises

- Convert the `Image` class to a template class, where the template parameter
  determines the type to use for the image intensities. Modify the rest of the
  code to make use of it

- Convert the `Dataset` class to a template class, where the template parameter
  determines the type to use for the image intensities. Modify the rest of the
  code to make use of it

