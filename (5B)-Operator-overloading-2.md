[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# General rules for operator overloading

As we saw in the previous session, there are two ways we can declare operators: as standalone non-member functions, or as member functions (aka *methods*). But which approach should be used in any given context? This will depend on the specific operator and the type of its operands. 

Some operators can *only* be declared as class members:
- assignment `=`
- subscript `[]`
- function call `()`
- pointer member access `->`

Other operators can be declared as either standalone functions or class members, while others can only be declared as standalone functions. It can be difficult to figure out which is best, but in general:
- *unary* operators will be declared as class members.
- *binary* operators:
  - will often be declared as standalone functions if they do not modify either operand and/or there is some symmetry to the operation. For example, `a*b` should not modify either `a` or `b`, and the operation is symmetric between `a` & `b` &ndash; it is therefore best declared *outside* the class (if possible). The same logic applies to e.g. `a/b`, even though technically the operation is not symmetric.
  - will often be declared as methods (class members) if they modify the LHS operand. For example, `a+=b` will modify the LHS operand (`a`), and is therefore best declared as a class member.
  - can only be declared as standalone functions if the LHS operand is of a different type. The main example here is the stream insertion and extraction operators (e.g. `std::cout << x`), since the LHS is of class `std::ostream` (or `std::istream` for the stream extraction operator).

In some cases, operators will require access to private class members, and the public methods that would be required to allow it to work cannot or should not be added to the class interface. There are two ways to deal with this: declare the operator as a class member (if possible), or declare the operator as a [`friend` function](#friend-function).

As a general rule, operators should retain their original meaning to avoid confusion for other developers. If your class overloads the addition operator, its action should make sense as an addition!

> [!TIP]
> Operator overloading should be used sparingly, and only where it makes sense and helps other parts of the code to be cleaner and more expressive.

We've already seen examples of overloading:
- the stream insertion operator (`std::cout << x`)
- the logical negation operator (`!x`)
- the subscript operator (`x[0]`)
- the function call operator (`x(i,j)`)

<br>

> ▶️ Create a new project, and write a class to represent a 3D vector, called `Vector3D`. Its attributes should consist of a `std::array` of 3 `double`. Also write a `main()` function where you can declare an instance of your class and test its operation as you develop the rest of the code. 
>
> Make sure the default constructor, the copy constructor, any other appropriate constructor(s), and the copy assignment operator are all available.
>
> Add the subscript operators to allow the individual components to be accessed, for both read-only and read-write operations. 
> 
> Add the stream insertion operator to print out the vector to terminal.
>
> Add the logical negation operator to test whether the vector is zero (all its components are zero).
> 
> Add statements to your `main()` function to test all aspects of your class's operation.
>
> *[🔍 check your answer](../tree/5B_vector3D/examples/5B/vector3d/)*

<br>

In this session, we'll cover the comparison and arithmetic operators.

# Overloading the comparison operators

## The equality operator

The equality operator (`==`) is a binary operator that does not modify its operands, and returns `true` if the two operands are equivalent. As with constructors and destructors, it is possible to explicitly request a default equality operator using the `= default;` syntax. In contrast to the constructor and destructor however, this operator is not *implicitly* declared (in most circumstances); if you wish to use the default implementation, you need to explicitly request it (using `= default`). 

The default version of the equality operator essentially goes through each class member and uses its equality operator: if *all* members evaluate as equal, the class as a whole evaluates as equal. Most of the time, this is exactly what we want, in which case we can declare it as `= default;`.

This is how the default equality operator can be explicitly declared, when implemented as a member function:
```cpp
class MyClass 
  public:
    ...
    bool operator== (const MyClass& rhs) const = default;
    ...
};
```
and when implemented as standalone non-member function:
```cpp
class MyClass 
  public:
    ...
    friend bool operator== (const MyClass& lhs, const MyClass& rhs) = default;
    ...
};
```

> [!NOTE]
> If the class contains private attributes, the explicitly-defaulted equality operator must be declared as a friend if declared as a non-member function (otherwise it has no access to these members!).
>
> Note also that it is not possible to request the default equality operator if any of the attributes are references. In such cases, you will need to write the implementation yourself.

But we can also define it differently if necessary. For example, we may have some 'dummy' variables in the class that shouldn't be taken into account when checking for equality. Or we may have a class that represents an angle, and we want to allow (for example) 350° to evaluate as equal to -10°.

<br>

> ▶️ Modify your Vector3D class to ensure it has a valid equality operator. Add code to check that it works as expected in your `main()` function. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_equality_operator/examples/5B/vector3d/) (or check the [diff](../commit/5B_vector3D_equality_operator))*

<br>


### Using different types of operands

The equality operator can be defined to check for equality between different *types* of operands. For example, we might have another vector class that stores its data as `float` or `int`: testing for equality would be equally valid in this case. 

To do this, we simply need to provide the desired types for the LHS and RHS operands. However, when declaring the operator as a member function, the LHS must always be of our class type. There is no such restriction when declaring it as non-member function.

<br>

> ▶️ Add two more equality operators for your Vector3D class, where the LHS or RHS respectively have type `double`, to allow users to check whether all elements have been set to the same single value. It should return `true` if all elements of `Vector3D` are equal to the value specified. Add code to check that it works as expected in your `main()` function. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_other_equality_operator/examples/5B/vector3d/) (or check the [diff](../commit/5B_vector3D_other_equality_operator))*

<br>

> [!TIP]
> You can often write operators in terms of other operators. For example, remember that `v==d` should return the same as `d==v`.

## The inequality operator

The inequality operator can be overloaded in exactly the same way as the equality operator &ndash; you just need to use the name `operator!=`. 

However, since C++20, you typically don't need to do this as the compiler will implicitly rewrite statements such as `x!=y` as `!(x==y)` *if the equality operator has already been overloaded* (note that it does this by rewriting the code at the point of use, rather than actually declaring the inequality operator).

<br>

> ▶️ You should have 3 equality operators for your class, so the compiler should already be able to handle `!=` operations (remember we are using the C++20 version of the standard). Add code in your `main()` function to verify that the matching inequality operations do indeed work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_inequality_operator/examples/5B/vector3d/) (or check the [diff](../commit/5B_vector3D_inequality_operator))*

<br>

## The relational operators

The remaining relational operators (`<`, `<=`, `>`, `>=`) can be overloaded in exactly the same way as the equality & inequality operators. However, in this case there is no implicit or explicit default declaration: you will need to implement them yourself. 

<br>

> ▶️ Add all the relational operators (`<`, `<=`, `>`, `>=`) to your `Vector3D` class, to handle comparisons between:
> - `Vector3D` &lrarr; `Vector3D`
> - `Vector3D` &lrarr; `double`
> - `double` &lrarr; `Vector3D`
>
> In all cases, your operator should only return `true` if the comparison is true for each element. In other words, `V1 < V2` is `true` only if `V1[0]<V2[0] && V1[1]<V2[1] && V1[2]<V2[2]`.
>
> Add code in your `main()` function to verify that these operators work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_relational_operators/examples/5B/vector3d/) (or check the [diff](../commit/5B_vector3D_relational_operators))*

<br>

> [!NOTE]
> The way the comparisons above are implemented is for *illustrative purposes only*. There is no unambiguous way to compare vectors like this. We might consider a vector to be greater than another if its length is greater, or we could use [lexicographic ordering](https://www.pythonmorsels.com/lexicographical-ordering/). There is no single, universally agreed definition of what less-than means when comparing two vectors, or comparing a vector to a number. 
>
> This is an example of how operators can be abused to perform operations that are not aligned with other people's understanding of the meaning of that operator. In practice, an implementation of a 3D vector class would most likely *not* provide operator overloads for these comparisons.

<br>

> [!TIP]
> If you've done the exercise above correctly, you will have written 12 operator overloads (!). This is quite a lot of code for what are relatively obvious operations. 
>
> To help mitigate this, the C++20 standard introduced the [3-way comparison operator](https://www.geeksforgeeks.org/cpp/3-way-comparison-operator-space-ship-operator-in-c-20/) (`<=>`). This allows us to write a single operator to indicate whether the values are equal, less-than, greater-than or unordered (to handle special values such as Not-a-Number), from which all other operations can be either implicitly declared or generated.
>
> This is a new feature and beyond the scope of this course, but you are free to use it in your own code if you feel confident in its use.

# Overloading the arithmetic operators

We can also overload the arithmetic operators to allow operations such as addition, subtraction, multiplication, division, and modulo. These come in two variants: basic arithmetic operators (`+`, `-`, `*`, `/`, ...) and compound arithmetic operators (`+=`, `-=`, `*=`, `/=`, ...). 

# Basic arithmetic operators

These are binary operators best defined as non-member functions (though they can and often will be `friend` functions). They will normally return a new instance of the class. They can be overloaded like this:
```cpp
class MyClass {
  ...
  friend MyClass operator+ (const MyClass& a, const MyClass& b);
  friend MyClass operator- (const MyClass& a, const MyClass& b);
  friend MyClass operator* (const MyClass& a, const MyClass& b);
  friend MyClass operator/ (const MyClass& a, const MyClass& b);
};
```
or if they do not need to be declared as `friend`:
```cpp
class MyClass {
  ...
};

MyClass operator+ (const MyClass& a, const MyClass& b);
MyClass operator- (const MyClass& a, const MyClass& b);
MyClass operator* (const MyClass& a, const MyClass& b);
MyClass operator/ (const MyClass& a, const MyClass& b);
```

For example, we could define a class to hold complex numbers, and define the multiplication operator like this:
```cpp
class Complex {
  public:
    Complex () = default;
    Complex (double real, double imag): m_real (real), m_imag (imag) { }
    ...

    friend Complex operator* (const Complex& a, const Complex& b) {
      // return using list initialisation (invokes the Complex(double,double) constructor):
      return {
          a.m_real*b.m_real - a.m_imag*b.m_imag,
          a.m_real*b.m_imag + a.m_imag*b.m_real
        };
    }

    ...

  private:
    double m_real, m_imag;
};
```
This allows us to use our `Complex` class like this:
```cpp
// declare two complex numbers, a=1+i, b=2-3i:
Complex a (1.0, 1.0), b (2.0, -3.0); 

auto c = a*b;  // <- returns c=5-i
```

<br>

> ▶️ Add all the addition and subtraction operators (`+`, `-`) to your `Vector3D` class, to handle addition and subtraction between objects of type `Vector3D`.
>
> Add code in your `main()` function to verify that these operators work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_addition/examples/5B/vector3d/) (or check the [diff](../commit/5B_vector3D_addition))*

<br>

### Using different types of operands

As was the case with the equality operator, we can also overload the arithmetic operators to handle operations where the LHS & RHS have different types. As before, all we need to do is to provide the appropriate types as LHS & RHS. In this case, it really makes sense to write these operators as non-member functions, as this allows us to use different types as the LHS.

<br>

> ▶️ Add all the addition, subtraction, multiplication and division operators (`+`, `-`, `*`, `/`) to your `Vector3D` class, to handle operations between objects of type `Vector3D` and `double`, for both cases where the `double` is on the LHS or RHS.
>
> Add code in your `main()` function to verify that these operators work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_arithmetic_double/examples/5B/vector3d/) (or check the [diff](../commit/5B_vector3D_arithmetic_double))*

<br>


# The increment / decrement operators

It is also possible to overload [the increment (`++`) and decrement (`--`) operators](https://www.geeksforgeeks.org/cpp/increment-and-decrement-operator-overloading-in-c/). There are two variants for each of these: prefix and postfix, which differ in their return value: the prefix operator (`++x`) returns the value of `x` *after* `x` has been incremented, whereas the postfix operator (`x++`) returns the value that `x` held *before* it was incremented. To illustrate:
```cpp
int x = 5;
std::cout << ++x << "\n";     // <- prints out the value 6
std::cout << x++ << "\n";     // <- also prints out the value 6
std::cout << x << "\n";       // <- even though x now has value 7
```

## The prefix increment / decrement operator

This is a unary operator that is typically overloaded as a member function (though it is also possible to overload it as a non-member function). To illustrate:
```cpp
class MyInt {
  public:
    ...
    MyInt& operator++ () { m_value += 1; return *this; }
    ...
  private:
    int m_value;
};
```
The example above is somewhat contrived (why define a class to hold an `int`, when you can simply use a standard `int`?), but it illustrates the main ideas. The operator returns a *reference* to the current instance of the object by [returning `*this`]((4B)-Basics-of-Object-Oriented-Programming:-classes#the-this-pointer-referring-to-the-current-instance). This means that `++x` returns a reference to `x` itself, which allows it to be used in more complex constructs. For example, if we had a function that expected an instance of our `MyInt` class as an argument, e.g.:
```cpp
void print (const MyInt& x); 
```
We could write constructs such as:
```cpp
MyInt val;
...

print (++val);
```
This wouldn't be possible if `operator++` didn't return a (reference to a) `MyInt` object.

The decrement operator (`operator--()`) can be overloaded in exactly the same way:
```cpp
class MyInt {
  public:
    ...
    MyInt& operator++ () { m_value += 1; return *this; }   // <- prefix increment
    MyInt& operator-- () { m_value -= 1; return *this; }   // <- prefix decrement
    ...
  private:
    int m_value;
};
```

## The postfix increment / decrement operators

This is also a unary operator, which is typically overloaded in the same way as the prefix version, but to allow the two cases to be distinguished, the postfix version is specified as accepting an additional argument of type `int` (whose name can be omitted). This is what this looks like for our previous example:
```cpp
class MyInt {
  public:
    ...

    // prefix increment & decrement:
    MyInt& operator++ () { m_value += 1; return *this; }
    MyInt& operator-- () { m_value -= 1; return *this; }

    // postfix increment & decrement:
    MyInt operator++ (int) { MyInt tmp = *this; m_value += 1; return tmp; }
    MyInt operator-- (int) { MyInt tmp = *this; m_value += 1; return tmp; }
    ...
  private:
    int m_value;
};
```
Note that in contrast to the prefix version, the postfix operator will typically return a *copy* of a *temporary instance* of our class, created *before* the current instance is incremented or decremented. It is this copy of the original that will then be passed on and used in more complex constructs, which is the intended behaviour of this operator.

> [!TIP]
> While there are many legitimate reasons to overload these operators (for example, this is used in the implementation of many STL iterators), it is not something that we will need to do on this course.


# A common application: storing images

Our programs will often need to operate on 2D arrays (or 3D, 4D, etc.), as we saw in the last session with [our simple 3×3 `Matrix` class]((5A)-Operator-overloading#const-and-non-const-variants). However, that simple `Matrix` class was restricted to a size of 3×3, which makes it unsuitable for general use: we need a dynamically-sized class capable of holding a multidimensional array of any size.

In this section, we are going to set up a simple class to hold a dynamically-sized 2D array of intensities: an `Image`. But how do we store the image intensities? In our previous `Matrix` example, we used a `std::array<std::array<double>,3>,3>`, which is well suited to this purpose *when the array size is fixed*. For a dynamically-sized array, we could instead use a vector of vectors, e.g. `std::vector<std::vector<int>>`. Assuming we want to store the image intensities as `int`, this would look like this:
```cpp
class Image {
  public:
    ...
  private:
    std::vector<std::vector<int>> m_data;
};
```
This is perfectly safe and legal C++, though there are some disadvantages to the approach:

#### Allocation is complicated

Consider the constructor for such an image, where we specify an initial size of `rows` × `cols`:
```cpp
class Image {
  public:
    Image (int rows, int cols) {
      for (int n = 0; n < rows; n++) 
        m_data.push_back (std::vector<int>(cols,0));
    }
    ...
```
As you can see, we need to populate a vector of row vectors, making sure each row vector is set to the correct size (number of columns).

> [!NOTE]
> The constructor above is written this way to help illustrate what is going on. In practice, it can be written in a much more elegant and efficient way like this:
> ```cpp
> class Image {
>   public:
>     Image (int rows, int cols) : m_data (rows, std::vector<int>(cols, 0)) { }
> ```

#### Resizing is complicated

Likewise, resizing the image is complicated, since we may need to add / erase rows, and ensure that each row is resized (if preserved) or allocated to the right size (if newly added). This might look like this:
```cpp
class Image { 
  public:
    ...
    void resize (unsigned int rows, unsigned int cols) 
    {
      // work out how many rows need to be resized: all of them, 
      // or if the new size has fewer rows, the new number of rows:
      const unsigned int nrows_to_resize = std::min (m_data.size(), rows);

      // resize the existing rows that will remain:
      for (int n = 0; n < nrows_to_resize; n++)
        m_data[n].resize (cols,0);

     // add any new rows that need to be added (if new size has more rows):
     m_data.resize (rows, std::vector<int>(cols,0));
   }
```

#### It is less efficient

The reason why using a `std::vector<std::vector<int>>` is less efficient is harder to explain, but briefly: 
- we need to allocate one row vector per row, plus the vector of rows: this requires many more memory allocations than are strictly needed, and each memory allocation is a relatively expensive operation.
- access to a given image intensity requires traversing through two layers of our data structure, which incurs a slight additional overhead (for the motivated reader: this is due to the additional pointer dereference operations within the `std::vector` class).
- storing a `std::vector` requires storing additional information than just the data it holds (at least its size and a pointer to the memory region holding the data). Storing a vector of vectors therefore takes up more memory unnecessarily.

## Storing multi-dimensional data

In general, storing multi-dimensional data can be achieved more efficiently by allocating a single memory region to hold all of the data, and using knowledge of how the data is arranged within that region to access individual intensities. This is best illustrated graphically (the diagram below is taken from [an Illustrated Guide to Shape and Strides](https://ajcr.net/stride-guide-part-1/), which is actually about the [numpy module](https://numpy.org/) in Python):

![illustration of shapes and strides](assets/2d_array.png)

The idea is to store all the data in a single large 1D array, where each row is stored contiguously one after the other, in order. In the example above, the intensities for the first row are stored first, in order. This is then followed immediately after by the intensities for the second row, in order, and so on. 

Given this arrangement, you should be able to convince yourself that:
- the total size required for the large 1D array is $n_{rows} \times n_{cols}$.
- the intensity for the entry at position $(i,j)$ can be found in the large 1D array at position $i+n_{cols}*j$.


## Creating an `Image` class

With this framework, we can start setting up our `Image` class.

The purpose of the following exercises is two-fold:
- to show you how to display images on the terminal using the [terminal_graphics library](https://github.com/jdtournier/terminal_graphics);
- to demonstrate how to set up a class with a very complete set of operator overloads.

<br>

> ▶️ Create a new class called `Image`, which will store 3 attributes:
> - a single `std::vector<int>` to store all the image intensities;
> - two integers to hold the width and height of the image.
>
> Your class should also have:
> - a default constructor;
> - a copy constructor;
> - a copy assignment operator;
> - a constructor that accepts two arguments of type `int` to provide the initial size of the image;
> - `width()` and `height()` methods to query the width and height of the image;
> - overloaded function call operators (`operator()`) to access the image intensities at a given pixel location.
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_class/examples/5B/image/) (or check the [diff](../commit/5B_image_class))*

<br>

> ▶️ Modify your `Image` class to overload the stream insertion operator, which should print out the size of the image in the format "10 x 20" for an image of width 10 and height 20.
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_stream/examples/5B/image/) (or check the [diff](../commit/5B_image_stream))*

<br>

> ▶️ Modify your `Image` class to overload the equality and inequality operators, which should check that the image sizes match, and also that all pixel intensities match.
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_equality/examples/5B/image/) (or check the [diff](../commit/5B_image_equality))*

<br>

> ▶️ Modify your `Image` class to add a `resize()` method, taking two integers for the new width & height of the resulting `Image`. For simplicity, don't worry about preserving the current contents of the image.
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_resize/examples/5B/image/) (or check the [diff](../commit/5B_image_resize))*

<br>

> ▶️ Modify your `Image` class to overload the relational operators. These should only return `true` if the condition holds everywhere; in other words, `a<b` means that $a(i,j) \lt b(i,j)$ for all (i,j) in the image. If the sizes of the images don't match, we consider this an error, and throw an exception.
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_relational/examples/5B/image/) (or check the [diff](../commit/5B_image_relational))*

<br>

> ▶️ Modify your `Image` class to overload the relational operators to allow comparisons with an integer value (whether as RHS or LHS). These should only return `true` if the condition holds everywhere; in other words, `a<b` means that $a(i,j) \lt b$ for all (i,j) in the image. 
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_relational_int/examples/5B/image/) (or check the [diff](../commit/5B_image_relational_int))*

<br>

> ▶️ Modify your `Image` class to overload the basic arithmetic operators (`+`, `-`, `*`, `/`), which should return an `Image` where each pixel intensity is the result of the operation on the corresponding elements in the operands (i.e. the operations are performed element-wise).
>
> Add code in your `main()` function to verify that your class works as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_image_basic_arithmetic/examples/5B/image/) (or check the [diff](../commit/5B_image_basic_arithmetic))*

<br>

## Displaying images on the terminal

At this point, it would be great to be able to display our images. For this, we can use the [terminal_graphics library](https://github.com/jdtournier/terminal_graphics), which provides the `termviz::imshow()` function for just this purpose. Furthermore, by some happy coincidence, our `Image` class provides just the right interface for this function. All we need to do is include the `"termviz.h"` header, and invoke the `termviz::imshow()` method with our `Image` as the first argument, and the minimum and maximum range as the second & third arguments:
```cpp
#include <termviz.h>

...
Image im (128, 128); 
...
termviz::imshow (im, 0, 10);
```
In the above example, pixels with intensity 0 (or lower) will show up as black, and pixels with intensity 10 (or higher) will show up as white, and anything in between will be displayed as the appropriate shade of grey.

If our images are too small, we can also make them larger using the `termviz::magnify()` function, which takes our image and an integer scale factor, and returns a version of our image magnified by that factor. This can be used directly within the `termviz::imshow()` call. For example, this displays the image magnified by a factor of 4, scaled to the range [0, 10]:
```cpp
#include <termviz.h>

...
Image im (128, 128); 
...
termviz::imshow (termviz::magnify (im, 4), 0, 10);
```

<br>

> ▶️ Modify your `main()` function to create two `Image` objects of size 128×128. Write code to set the values in the first image to $a(i,j) = i$, and the intensities in the second image to $b(i,j) = j$. Display these images on the terminal, and verify that the images have been correctly initialised.
>
> Now write additional code to display the results of the following operations, and verify their correct operation:
> - `a+b`
> - `a-b`
> - `a*b`
>
> Note that the [min, max] range is not automatically determined: you will need to work out what the appropriate range of values is in each case, and supply this information to the `termviz::imshow()` function.
>
> *[🔍 check your answer](../tree/5B_image_termviz/examples/5B/image/) (or check the [diff](../commit/5B_image_termviz))*

<br>

> ▶️ Modify your `Image` class to overload the basic arithmetic operators to allow operations with an integer value (whether as RHS or LHS). 
>
> Add code in your `main()` function to verify that your class works as expected. Also verify that your program can compute more complex expressions such as: `a/(b+1)` or `a+256-2*b`.
> 
> *[🔍 check your answer](../tree/5B_image_basic_arithmetic_constant/examples/5B/image/) (or check the [diff](../commit/5B_image_basic_arithmetic_constant))*

<br>

> ▶️ Modify your `Image` class to overload the compound arithmetic operators (`+=`, `-=`, `*=`, `/=`) to allow in-place operations, for the case where RHS is an `Image` type and when it is an `int`. 
>
> Add code in your `main()` function to verify that your class works as expected. Also verify that your program can compute more complex expressions such as: `a /= (b+1)` or `a+=256-2*b`.
> 
> *[🔍 check your answer](../tree/5B_image_compound_arithmetic/examples/5B/image/) (or check the [diff](../commit/5B_image_compound_arithmetic))*

<br>

By now, you should have a class that you can use in your own code if you wish, that already provides a very complete set of operators. 

> [!NOTE]
> The main purpose of the exercises above is to give you the opportunity to get familiar with operator overloading. In practice, it is rare that we need to overload that many operators &ndash; indeed, most problems can be solved without *any* operator overloading! However, operator overloading is an integral part of C++, and something you need to understand in case you come across code that depends on it.

<br>

> [!CAUTION]
> Once introduced to operator overloading, it can be tempting to use it everywhere &ndash; often in places where it doesn't really make much sense! Please restrict your use of operator overloading to cases where it is clearly the superior solution, or the problem requires it. In particular, if the purpose of any of your operators isn't immediately obvious to an outside observer, you should probably be using a regular named method instead!

<br>

# Summary

- While most operators can be overloaded, it doesn't always make sense to do so!
- Operators can be overloaded as member functions (*methods*), or as standalone non-member functions.
  - there are some rules and guidelines as to when one approach should be used rather than the other.
  - Unary operators and operators that modify the LHS tend to be implemented as member methods.
  - binary operators that do not modify the operands tend to be implemented as non-member functions.
  - the assignment (`=`), subscript (`[]`), and function call (`()`) operators are always implemented as methods.
- A regular multi-dimensional array can be stored as a 1D array, and individual elements can be accessed by understanding the mapping between their coordinates and their position (offset) into the 1D storage array.
  - in such cases, the function call operator is useful as a multi-dimensional indexing operator.
- 2D arrays (images) can be displayed on the terminal using the [terminal_graphics library](https://github.com/jdtournier/terminal_graphics)'s `termviz::imshow()` function.
