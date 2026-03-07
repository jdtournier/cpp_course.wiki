[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# ⚠️ UNDER CONSTRUCTION ⚠️

---

---



# Class Templates

- Concept and Motivation: Applying the generic principle to data structures (e.g., creating a generic `Pair` or a simplified `Vector` that can hold any data type).

- Defining Class Templates:
  - Placing the `template <typename T>` prefix before the class definition.
  - Using the type parameter `T` within the class definition for data members and methods.

- Instantiating Class Templates:
  - Creating objects by explicitly specifying the type upon declaration (e.g., `Pair<std::string, int> user_data;`).
  - Templates with Multiple Parameters: Using multiple type parameters (e.g., `template <typename T1, typename T2>`).


---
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

