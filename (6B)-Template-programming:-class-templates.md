[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# Class Templates

In the last session, we introduced the concept of *template functions*. The same concept can be extended to classes, allowing us to define *generic classes*, where the *type* of some members (or some other *non-type* parameters) is provided by the code making use of the class.

To illustrate, let's revisit the `Vector3D` class that we had [set up in earlier sessions]((5B)-Operator-overloading-2). At its simplest, this took the form:
```cpp
class Vector3D {
  public:
    Vector3D() : m_data({ 0.0, 0.0, 0.0 }) { }

    double& operator[] (int n) { return m_data[n]; }
    const double& operator[] (int n) const { return m_data[n]; }

  private:
    std::array<double,3> m_data;
};
```

We may wish to convert this into a template class, allowing the user of the class to specify what *type* of data to hold (`double`, `float`, `int`, or maybe even [complex numbers](geeksforgeeks.org/cpp/complex-numbers-c-set-1/)). This can be done by prefixing the class declaration with the `template` keyword, and declaring the name for the generic type to use. At that point, we can simply use the name of this (as yet unknown) type instead of what we had used previously (`double` in the above):
```cpp
template <typename X> class Vector3D {
  public:
    Vector3D() : m_data({ 0.0, 0.0, 0.0 }) { }

    X& operator[] (int n) { return m_data[n]; }
    const X& operator[] (int n) const { return m_data[n]; }

  private:
    std::array<X,3> m_data;
};
```
As you can see, the only change we made consists of adding `template <typename X>` in front of the class declaration, then using `X` as the type wherever relevant.

At this point, we can use our class by providing the type to be used in the declaration of any objects of that type:
```cpp
...
Vector3D<double> pos;
...
```
You should immediately recognise this syntax: this is exactly how we have been declaring instances of `std::vector` or `std::array` throughout this module &ndash; and that's because these classes are themselves *template* classes.

## Template type parameters

As was the case with functions, we can declare template *type* parameters, which allows us to then instantiate objects of that class that are specifically tailored to hold the type we need. The example above demonstrated how to do this for a single type, but as with functions, we can declare classes with several generic types. 

The following example illustrates the use of multiple template type parameters to provide a *key/value store* &ndash; a commonly used data structure, also known as an [associative container](https://www.geeksforgeeks.org/cpp/sequence-vs-associative-containers-cpp/) or a [dictionary (particularly in Python)](https://www.geeksforgeeks.org/python/python-dictionary/). 
```cpp
// a template struct to hold a key and associated value, 
// both of which have (potentially different) generic types:
template <typename Key, typename Value> struct KeyValuePair {
    Key key;
    Value value;
};


// A class to hold a lookup table, consisting of a list of key/value pairs.
// This provides functionality to look up the value stored for a given key.
template <typename Key, typename Value> class LookupTable {
  public:
    // Add a key/value pair to the table.
    // This returns a reference to the table to allow chaining:
    LookupTable& add (const KeyValuePair& kv) {
      m_data.push_back (kv);
      return *this;
    }

    // return the value stored for the key provided:
    const Value& get (const Key& key) const {
      for (const& item : m_data)
        if (item.key == key)
          return item.value;
      throw std::runtime_error ("item not found");
    }

  private:
    std::vector<KeyValuePair<Key,Value>> m_data;
};
```

This can be used to set up a lookup table, and store *values* associated to a *key*. We can then request the *value* for a given *key* at a later stage. For example:
```cpp
LookupTable<std::string,float> parameters;

// populate the lookup table:
parameters.add ({ "sampling interval", 0.2 })
          .add ({ "sampling duration", 12.0 })
          .add ({ "maximum voltage", 5.0 })
          .add ({ "minimum voltage", -5.0 });
```
Note that we can chain the `add()` calls one after the other because each call returns a reference to its parent class via the `this` pointer (this is an example of a [fluent interface]((4B)-Basics-of-Object-Oriented-Programming%3A-classes#the-this-pointer-referring-to-the-current-instance)).

Once populated, we can request the values stored by providing the matching key:
```cpp
float sample_interval = parameters.get ("sampling interval");
...
```

> [!NOTE]
> The C++ Standard Template Library already provides a ready-made associative container: [`std::map`](https://www.geeksforgeeks.org/cpp/map-associative-containers-the-c-standard-template-library-stl/). It is designed for this exact purpose, and much better optimised to store and retrieve keys & values than the example above!
>
> In practice, you are strongly encouraged to use these standard containers rather than trying to create your own: these have been highly optimised for both performance and robustness across many different situations.

<br>

> ▶️ Providing a running average of some noisy measurement is a common requirement in many applications. Write a template class to hold the last 10 measurement, provided as values of some generic type, and provide methods to record the most recent measurement, and to report the current running average.
>
> Write a `main()` function to demonstrate the use of your running average class.
>
> *[🔍 check your answer](../tree/6B_template_running_average/examples/6B/running_average/)*

<br>

> ▶️ Go back to the Matrix project we started in [a previous session]((5A)-Operator-overloading#const-and-non-const-variants), and convert your `Matrix` class into a template class, allowing the user of your class to specify the data type to be stored. 
>
> **[Click here to access the initial project files](../tree/main/examples/6B/matrix/)**
>
> *[🔍 check your answer](../tree/6B_template_matrix/examples/6B/matrix/) (or check the [diff](../commit/6B_template_matrix))*

<br>

> ▶️ Go back to the Image project we started in [a previous session]((5B)-Operator-overloading-2#a-common-application-storing-images), and convert your `image` class into a template class, allowing the user of your class to specify the data type to be stored. 
>
> **[Click here to access the initial project files](../tree/main/examples/6B/image/)**
>
> *[🔍 check your answer](../tree/6B_template_image/examples/6B/image/) (or check the [diff](../commit/6B_template_image))*

<br>

> ▶️ Carrying on with the previous example, extend the template `Image` class by overloading the basic arithmetic operators, starting from [the previous non-template implementation](../blob/5B_image_termviz/examples/5B/image/image.h#L146-L184).
>
> Also copy over the [corresponding `main.cpp` file](../blob/5B_image_termviz/examples/5B/image/main.cpp) and amend it as necessary to perform the equivalent operation using the data type `short`. 
>
> *[🔍 check your answer](../tree/6B_template_image_functions/examples/6B/image/) (or check the [diff](../commit/6B_template_image_functions))*

<br>



## Template non-type parameters

As we saw with functions, it is also possible to declare non-type template parameters, which can be used to specify some compile-time constant specific to the particular instance of the class we wish to use. 

To illustrate this, let's come back to our `Vector3D` class, and consider a situation where we actually only need a 2D vector. Or maybe we need to store higher-dimensional data (position + time, for example). We could copy & paste the `Vector3D` class, call it `Vector2D`, and make the necessary changes to convert it to a 2D class. And we could do the same for a `Vector4D` class, etc. However, these would essentially be identical to the original `Vector3D` class, with very minimal differences. 

Instead, we can declare the dimensionality of our `Vector` class as *non-type* template argument, like this:
```cpp
template <typename X, int D> class Vector {
  public:
    Vector() : m_data({ }) { }

    X& operator[] (int n) { return m_data[n]; }
    const X& operator[] (int n) const { return m_data[n]; }

  private:
    std::array<X,D> m_data;
};
```
Note that the only changes we made to the above code is the addition of `int D` within the template argument specifier, using `D` as the size argument for the `std::array`, and initialising the array with an empty initialiser list (which zero-initialises all members, regardless of the size of the array).

We can then use our `Vector` class to set up a 2D vector as follows:
```cpp
...
Vector<double,2> pos;
...
```
You will immediately notice that this is the exact syntax we have been using to declared objects of type `std::array` throughout this module &ndash; again, that is indeed exactly how the `std::array` class is itself implemented!


<br>

> ▶️ Modify the running average template class that you wrote earlier to allow the size of the running average to be specified as a template non-type parameter.
>
> *[🔍 check your answer](../tree/6B_template_running_average2/examples/6B/running_average/)  (or check the [diff](../commit/6B_template_running_average2))*

<br>

> ▶️ Carry on with your Matrix project and extend your `Matrix` class so that you can specify its size. You can remove the `compute_determinant()` function as its computation is more complex for arbitrary matrix sizes.
>
> *[🔍 check your answer](../tree/6B_template_matrix_nontype/examples/6B/matrix/) (or check the [diff](../commit/6B_template_matrix_nontype))*

<br>

> ▶️ Carry on with the previous exercise, and this time extend your `Matrix` class so that you can specify its size along both axes independently. 
>
> *[🔍 check your answer](../tree/6B_template_matrix_nontype2/examples/6B/matrix/) (or check the [diff](../commit/6B_template_matrix_nontype2))*

<br>


# Using templates of more complex types 

So far, the types we have been using as template parameters have been relatively simple. But in general, any type can be used as the template argument. We have already seen that it is possible to declare a vector of strings:
```cpp
std::vector<std::string> vec;
```
or an array of vectors of strings:
```cpp
std::array<std::vector<std::string>> arr;
```
In the above declaration, the template type argument is `std::vector<string>` &ndash; which is itself a manifestation of a template type, with template type argument `std::string` &ndash; which is itself a class (defined as part of the C++ standard).

Indeed, there is no reason why we can't use our own complex data types as template type arguments, for example to instantiate an array of 10 `Matrix` objects, each of size 3×3:
```cpp
std::array<Matrix<float,3,3>,10> mat_list;
```
Or a dynamically-sized vector of `Image` objects:
```cpp
std::vector<Image<int>> im_list;
```
In each case, the compiler will substitute the type as described above, and attempt to compile the resulting code. As long as the type supplied supports all the necessary operations expected by the template class, the program is well-formed. 

## What if the type is not compatible?

If the type we supplied is lacking the expected features, this will cause compile-time errors at that point. 

For example, the `std::vector` class requires that its contents have well-defined copy and/or move assignment operators: this is required to allow insertion of elements at arbitrary positions. Consider the following example:
```cpp
#include <iostream>
#include <array>
#include <vector>

class MyClass {
  public:
    MyClass () = default;
    MyClass& operator= (const MyClass&) = delete;   // <- deleted assignment operator...

  private:
    std::array<double,3> m_p = { };
};


int main ()
{
  std::vector<MyClass> m;
  m.insert (m.begin(), { });     // <- ... makes it impossible to insert it into the vector!

  return 0;
}
```
If you try to compile the above, the compiler will produce a (very lengthy) error message containing a statement such as:
```
...
prog.cpp:18:12:   required from here
   18 |   m.insert (m.begin(), { });
      |   ~~~~~~~~~^~~~~~~~~~~~~~~~
/usr/include/c++/15.2.1/bits/stl_algobase.h:404:16: error: use of deleted function ‘MyClass& MyClass::operator=(const MyClass&)’
  404 |         *__out = std::move(*__in);
      |         ~~~~~~~^~~~~~~~~~~~~~~~~~
prog.cpp:8:14: note: declared here
    8 |     MyClass& operator= (const MyClass&) = delete;
...
```

Different template classes and functions will have different expectations for their template type arguments. This depends on exactly what the class or function is supposed to do!

## Example of a template of more complex types

To illustrate the above, consider the `std::sort()` function [introduced earlier]((2B)-Arrays-and-Standard-Library-containers#introducing-stl-algorithms), which is part of the Standard Template Library. By default, this will sort in ascending order, as defined by the less-than operator:
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
  std::vector<int> v = { 3, 7, 2, 5, 7, 6, 1, 9, 3, 8 };
  std::sort (v.begin(), v.end());

  for (auto x : v)
    std::cout << x << " ";
  std::cout << "\n";

  return 0;
}
```
The above program will produce:
```
1 2 3 3 5 6 7 7 8 9
```
as expected.

But what if we need to sort according to some completely different criterion? In this case, we can create a *function object* (as suggested by the final exercise in [the first operator overloading session]((5A)-Operator-overloading)). For example, if we wish to sort according to their remainder after division by some integer, we could add a class or struct to represent this function object:
```cpp
struct Compare {
  int m_d;
  bool operator() (int a, int b) const { return (a%m_d) < (b%m_d); }
};
```
and then provide an instance of this object, initialised with the value 3 for the member `m_d`, as the final argument to the `std::sort()` function:
```cpp
std::sort (v.begin(), v.end(), Compare { 3 });
```
This works because the `std::sort()` function is a template function, and accepts an (optional) argument to provide a custom less-than operator by way of a template type argument. In other words, it is declared as:
```cpp
template<class It, class Compare> void sort(It first, It last, Compare comp);
```

## Example: function optimiser

A good example to further illustrate how this can be used is for [function optimisation](https://en.wikipedia.org/wiki/Mathematical_optimization): identifying the parameters of a function that provide the maximum (or minimum) value of that function. There are many numerical optimisation algorithms available, and they can be applied to any (reasonably well-defined) function provided. In C++, this can be achieved by writing a template class to perform the optimisation, and providing the function to be optimised as a template type parameter.

A simple optimisation algorithm is the [Golden Section search](https://en.wikipedia.org/wiki/Golden-section_search), which is a technique for finding the minimum of a function inside a specified interval, as illustrated below. 

![Animation of the Golden Section Search](assets/golden_section_search.gif)

This can be written as a template class:
```cpp
#include <iostream>
#include <array>
#include <cmath>

// Note: objects of type Function must have function call operator defined!
template <class Function> class GoldenSectionSearch {
  public:
    GoldenSectionSearch (const Function& f, double a, double b) :
      m_f (f), m_range { a, b }  { }

    void iterate () {
      // two test points within the range:
      double x1 = m_range[1] - m_phi * width();
      double x2 = m_range[0] + m_phi * width();

      // if left-most point (x1) is lower, shift right edge of range to x2,
      // otherwise shift left edge of range to x1:

      if (m_f(x1) < m_f(x2))    // <- function call operator required here!
        m_range[1] = x2;
      else
        m_range[0] = x1;
    }

    double width() const { return m_range[1]-m_range[0]; }

    double minimum () const { return (m_range[0]+m_range[1])/2.0; }

  private:
    Function m_f;
    std::array<double,2> m_range;
    const double m_phi = (std::sqrt(5.0)-1.0)/2.0;  // <- the Golden ratio
};
```
In the above:
- The function to be minimised is provided in the constructor as the template type argument `f`, of generic type `Function`, and the initial interval for the search is provided by the range [ a, b]. 
- The `iterate()` method performs a single iteration of the search. 
- The `width()` method reports the width of the interval within which the solution is known to lie, which shrinks from one iteration to the next. 
- The `minimum()` method is used to report the current location of the minimum, estimated as the midpoint of the current range.

To provide a function to minimise, we can set up another class or struct to represent the function. The `GoldenSectionSearch` class expects the function supplied to it to have a [function call operator]((5A)-Operator-overloading#overloading-the-function-call-operator) defined, which should return the function value evaluated at `x`. The example below declares a suitable struct to represent a quadratic:
```cpp
struct Quadratic {
  double a, b, c;
  double operator() (double x) const { return a*x*x + b*x + c; }
};
```
We can then perform our Golden Section search by iterating until the width of the range is within our required tolerance:
```cpp
int main()
{
  Quadratic f { 1.0, -4.0, 4.0 };
  GoldenSectionSearch<Quadratic> search (f, 0.0, 5.0);

  while (search.width() > 1e-3)
    search.iterate();

  std::cout << "final minimum is at x = " << search.minimum() << "\n";

  return 0;
}
```

As you can appreciate, trying to provide an argument of some inappropriate type to our `GoldenSectionSearch` class will cause compiler errors. For example, trying to use a `std::string` instead of our `Quadratic` like this:
```cpp
  GoldenSectionSearch<std::string> search ("oops", 0.0, 5.0);
```
will produce a compiler error such as:
```
prog.cpp: In instantiation of ‘void GoldenSectionSearch<Function>::iterate() [with Function = std::__cxx11::basic_string<char>]’:
prog.cpp:44:19:   required from here
   44 |     search.iterate();
      |     ~~~~~~~~~~~~~~^~
prog.cpp:17:14: error: no match for call to ‘(std::__cxx11::basic_string<char>) (double&)’
   17 |       if (m_f(x1) < m_f(x2))
      |           ~~~^~~~
prog.cpp:17:24: error: no match for call to ‘(std::__cxx11::basic_string<char>) (double&)’
   17 |       if (m_f(x1) < m_f(x2))
      |                     ~~~^~~~
```
Which makes sense, given that a `std::string` is not a function that we can optimise! In particular, the `std::string` class does not provide the function call operator that the `GoldenSectionSearch` template class expects, which is what the compiler is complaining about in its error message.


## Defining template methods separately

Methods of template classes should always be fully defined in the header for that class, since the C++ code necessary for the compiler to generate the machine code must be available at the point of use, when the specific types involved are known. This means in practice, method definitions can just as easily be defined within the class, at the point of declaration &ndash; which is what we have been doing so far. 

In some cases, it may be desirable to separate the definition of methods from their in-class declaration. For example, we may wish to keep the class declaration as simple as possible, and move the definition of large complex functions somewhere else. A more compact class declaration makes it easier for other to understand how to use the class, and the opaque details can be provided later in the same file.

Defining a template class method outside the class is done in a similar way to regular class methods: the name of the method is prefixed by the name of the class, along with the scope resolution operator (`::`). However, we still need to include the template declaration prefix, *and* specify the template types in the class name (since the template arguments are very much part of the specific realisation of that class). 

To illustrate, consider the `GoldenSectionSearch` class above. We move its declaration (and full definition) to a separate header file to allow its re-use across projects. We can call this file `golden_section_search.h`, for example. For clarity, we only *declare* the methods within the class itself. In the second half of the *same* header file, we provide the full *definitions* for all the methods. This is what this might look like:
```cpp
#pragma once

#include <array>
#include <cmath>

//============================================
//   class declaration:
//============================================

// Note: objects of type Function must have function call operator defined!
template <class Function> class GoldenSectionSearch {
  public:
    GoldenSectionSearch (const Function& f, double a, double b);

    void iterate ();
    double width() const;
    double minimum () const;

  private:
    Function m_f;
    std::array<double,2> m_range;
    const double m_phi = (std::sqrt(5.0)-1.0)/2.0;  // <- the Golden ratio
};






//============================================
//   class methods:
//============================================

template <class Function>
GoldenSectionSearch<Function>::GoldenSectionSearch (const Function& f, double a, double b) :
      m_f (f), m_range { a, b }  { }


template <class Function> void GoldenSectionSearch<Function>::iterate ()
{
  // two test points within the range:
  double x1 = m_range[1] - m_phi * width();
  double x2 = m_range[0] + m_phi * width();

  // if left-most point (x1) is lower, shift right edge of range to x2,
  // otherwise shift left edge of range to x1:

  if (m_f(x1) < m_f(x2))    // <- function call operator required here!
    m_range[1] = x2;
  else
    m_range[0] = x1;
}


template <class Function> double GoldenSectionSearch<Function>::width() const
{
  return m_range[1]-m_range[0];
}


template <class Function> double GoldenSectionSearch<Function>::minimum () const
{
  return (m_range[0]+m_range[1])/2.0;
}
```

As you can appreciate, the class declaration is now very compact and to the point: we start with the public interface, and only declare the methods available: this provides a compact view of what the class is capable of and how to use it. In the second half of the file, clearly separated from the declaration, we provide the actual implementations, since these are required for any code that wants to use our class &ndash; but we keep them in a clearly labelled separate section. 

Note also that:
- The method definitions now need to be prefixed with `template <class Function>` &ndash; this is specific to our example: in general, this will need to match the declaration for the class itself.
- The name of the class used in the scope resolution is `GoldenSectionSearch<Function>` &ndash; not just `GoldenSectionSearch` as was the case within the class declaration. Again, this is specific to our specific example, and in general this will need to match the class declaration (in particular, it needs to match the way we might *declare* objects of this type).

> [!NOTE]
> As you can no doubt appreciate, separating definition from declaration for template class methods involves quite a bit of additional duplication, and adds some complexity to our code. Ensuring definitions remain in sync with their declarations as the code evolves can also add to the maintenance burden. For this reason, it is common to provide methods within the class, especially if they are relatively small. Separating definitions from declarations is more common for larger, more established projects that are widely used (making it worthwhile to keep the declaration clear and compact), and where the code has reached a sufficient level of maturity (so that changes are expected to be rare).


# Summary

- Template programming can be used to declare *generic* classes.
  - This allows the type of some members to be specified at the point of use (when the object is instantiated or declared).
- We have already been using template classes throughout this module: `std::vector` and `std::array`, amongst others.
- A template class is declared by inserting the template declaration prefix before the `class` keyword.
  - Template *type* and/or *non-type* parameters are provided within this prefix, and can then be used in the class definition.
- Template functions and classes can be used with other complex user-defined types &ndash; including other template types!
  - If the template function or class expects its template type argument to provide certain functionality, the compiler will produce an error at the point where the attempt is made to use the incompatible combination. 


