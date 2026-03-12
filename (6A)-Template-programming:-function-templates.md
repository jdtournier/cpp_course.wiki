[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)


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


> [!IMPORTANT]
> The concept of **polymorphism** is a central pillar of Object-Oriented Programming, and was [introduced in an earlier session]((4B)-Basics-of-Object-Oriented-Programming:-classes#polymorphism). It refers to the ability of defining a common interface for different objects. With template functions, we can write a single function to perform conceptually identical operations on objects of different types. This provides a way to accomplish *static* or *compile-time* polymorphism.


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
> [!NOTE]
> The template declaration `template <typename X>` is used to declare that in the declaration that follows, `X` is to be interpreted as the name of a generic type. However, the keyword `class` can be used instead of `typename`. In other words, the declaration could also be written as `template <class X>`, which is interpreted by the compiler as entirely equivalent (in this context).
>
> There are no strict rules regarding which of these you should use: they are both technically equivalent. However, many developers will follow the convention to use `template <typename X>` for simple data types (e.g. `int`, `double`, `std::string`), and reserve the use of `template <class X>` as a hint to signal that `X` is expected to be a more complex user-defined class rather than a primitive type.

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

<br>

> ▶️ Create a new project, and write a template function called `pow3()` that takes a single argument of some generic (template) type, and return its argument raised to the power 3 (computed using standard multiplications, not `std::pow()`), as a variable of the same type. 
>
> Write a short `main()` function to verify that your code works and can handle any numeric type.
>
> *[🔍 check your answer](../blob/6A_template_power3/examples/6A/power3/main.cpp)*

<br>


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

## Multiple arguments can be of the same template type

There can be more than a single argument of a template type. For example, this function allows a value to be added to each element of a vector, with the results stored in-place in the vector:
```cpp
template <typename T> void add_in_place (std::vector<T>& a, T b)
{
  for (auto& item : a)
    item += b;
}
```
As you can see, the generic type `T` features in both arguments: `std::vector<T>` and `T`.

As another example, we could overload this function to allow in-place addition of one vector to another. Here, each element in the vector `a` will have the corresponding element of the vector `b` added to it:
```cpp
template <typename T> void add_in_place (std::vector<T>& a, const std::vector<T>& b)
{
  if (a.size() != b.size())
   throw std::runtime_error ("vector sizes must be the same");

  for (unsigned int n = 0; n < a.size(); ++n)
    a[n] += b[n];
}
```
As you can see, the generic type `T` features in both arguments, but this time in different forms. You'll also note that the first argument `a` is passed by non-`const` reference (since we will need to modify its contents), while the second argument `b`  is passed by `const` reference (since we do not want it to be modified). Also, in this case we need to use a standard `for` loop as we need access to the index, to ensure we add the matching elements of `b` to each element of `a`.

## Multiple arguments can be of different template types

The function to add two vectors shown above is fine as long as both vectors are of the same type &ndash; but what if I need to add a vector of `int` to an existing vector of `double`? The function above will only accept two arguments *of the same type*. But we can declare the two arguments to be of different template types:
```cpp
template <typename T1, typename T2>
void add_in_place (std::vector<T1>& a, const std::vector<T2>&  b)
{
  if (a.size() != a.size())
   throw std::runtime_error ("vector size must be the same");

  for (unsigned int n = 0; n < a.size(); ++n)
    a[n] += b[n];
}
```

This means we can now use this template function in situations like this:
```cpp
std::vector<double> data (...);
...
std::vector<unsigned short int> increment (...);
...
add_in_place (data, increment);
```

## Template argument deduction

Note that issues can occur due to template argument deduction, when the types provided don't match where they should. Go through the following example to illustrate:

<br>

> ▶️ Create a new project, and a write a template function called `get_max(()`, which expects two arguments of a generic type `T`, and returns a variable of the same type, with value set to the maximum of the two arguments.
>
> Write a `main()` to test your function, and make sure it works as expected when provided with two `int` variables. Also check that it works as expected when provided with two variables of type `double`. What happens when you try your function with one argument of type `int`, and the other of type `double`?
>
> *[🔍 check your answer](../blob/6A_template_get_max/examples/6A/power3/main.cpp)*

<br>

As you can see, if our template function expects two arguments on the same generic type, and we provide it with two arguments of different types, the compiler is unable to work out which of the two options provided should be used as the generic type. The example above, should `T` be set to `int` or `double` when `get_max()` is presented with two arguments of these types? There is no right answer here, and this leads to a *template argument deduction/substitution failure*, due to *conflicting types for parameter `T` (`int` and `double`).*

This problem can often manifest in situations like the following:
```cpp
std::vector<int> v (...);

// loop over first 10 elements of v, or the end of the vector if smaller:
for (int n = 0; n < std::min (v.size(), 10); n++) {
  ...
}
```
In the example above, the call to `std::min()` will also cause a template argument deduction/substitution failure, because the type returned by `v.size()` is (typically) an `unsigned int` (maybe an `unsigned long int` on 64-bit systems). But the size of the literal `10` is understood to be `int` &ndash; and that is enough to cause an error due to the mismatch in the types.

> [!NOTE]
> The 'fix' for the example above is to [cast](https://www.geeksforgeeks.org/cpp/type-conversion-in-c/) one of the variables to the same type as the other, which then allows the compiler to figure out what `T` is supposed to be. There are several ways to perform type casting:
> - `(int) v.size()`: *[C-style casting: outdated, and not recommended]*
> - `int (v.size())`: *[better, but still considered poor practice]*
> - `static_cast<int> (v.size())`: *the modern C++ way to do this (very explicit)*
>
> This means the loop can be written as:
> ```cpp
> for (int n = 0; n < std::min (static_cast<int>(v.size()), 10); n++) {
> ...
> ```
> Note this will only be safe if the size of the vector `v` is guaranteed to be small enough to be represented by an `int` (i.e. smaller than 2^31 ≈ 2 billion)!


# Examples of template functions

## Generic algorithms

As we've already seen in the `compute_mean()` example, template functions can be used to implement *generic algorithms* that can then be used with any type that provides the expected interface. To illustrate, the following worked example computes the mean of any object that provides the interface we expect for a 2D array. 

<br>

> ▶️ Create a new project, and add an implementation of the 3×3 `Matrix` class that we had set up in [an earlier exercise]((5A)-Operator-overloading#const-and-non-const-variants). Make sure it implements *at least* the following methods:
> - `operator() (int i, int j)`: return a reference to the element (i,j)
> - `size (int axis)`: return the size of the matrix along the specified axis (`0` → *x*, `1` → *y*).
>
> Note that for convenience, you should also implement appropriate constructors, and overload the stream insertion operator so you can display the contents of the matrix on the terminal.
> 
> Write a `main()` function, and compile and run your program to double-check that everything works as expected.
>
> *[🔍 check your answer](../tree/6A_template_array_algo_matrix/examples/6A/array_algo/)*

<br>

> ▶️ Modify your project to add an implementation of the `Image` class that we had set up in [another earlier exercise]((5B)-Operator-overloading-2#creating-an-image-class). Make sure it also implements *at least* the following methods:
> - `operator() (int i, int j)`: return a reference to the element (i,j)
> - `size (int axis)`: return the size of the matrix along the specified axis (`0` → *x*, `1` → *y*).
>
> You do not need to overload all of the other operators for this exercise, but it's not a problem to include them. Again, for convenience, you should also implement appropriate constructors, and overload the stream insertion operator so you can display the contents of the image on the terminal.
> 
> Modify your `main()` function, and compile and run your program to double-check that everything works as expected.
>
> *[🔍 check your answer](../tree/6A_template_array_algo_image/examples/6A/array_algo/)  (or check the [diff](../commit/6A_template_array_algo_image))*

<br>

> ▶️ Modify your project to add a template method to compute the mean of a 2D array, which accepts a single argument of a generic template type, and returns the computed mean as a `double`. It should rely on the expectation that objects passed to it will provide the following methods:
> - `operator() (int i, int j)`: return a reference to the element (i,j)
> - `size (int axis)`: return the size of the matrix along the specified axis (`0` → *x*, `1` → *y*).
> 
> Modify your `main()` function to display the mean of a `Matrix` and an `Image` using your template function. Compile and run your program to double-check that everything works as expected.
>
> *[🔍 check your answer](../tree/6A_template_array_algo_mean/examples/6A/array_algo/)  (or check the [diff](../commit/6A_template_array_algo_mean))*

<br>

> ▶️ Modify your project to add a template method to return the tranpose of an array. This should accept a single argument of a generic template type, and returns an object of the same type, consisting of the transpose of the array. In other words, given an input array `A`, the returned object `B` should have the width(`B`) = height(`A`) and height(`B`) = width(`A`), and the elements of `B` should be set to $B(j,i) = A(i,j)$.
>
> Note that you may need to add additional methods to your class(es) to allow this type of operation.
> 
> Modify your `main()` function to display the transpose of a `Matrix` and `Image` objects using your template function. Compile and run your program to double-check that everything works as expected.
>
> *[🔍 check your answer](../tree/6A_template_array_algo_transpose/examples/6A/array_algo/)  (or check the [diff](../commit/6A_template_array_algo_transpose))*

<br>

We can even pass *functions* as template arguments:

<br>

> ▶️ Modify your project to add a template function called `for_each()` to apply an operation to each element of an array, storing the results in place. The function should acccepts two arguments of different generic types, the first one for the array to be processed, and the second for the operation to be applied, which will be supplied in the form of a function. The template function should replace the value of each element with the value returned by the operation provided as the second argument.
>
> 
> Modify your `main()` function to display the transpose of a `Matrix` and `Image` objects using your template function. Compile and run your program to double-check that everything works as expected.
>
> *[🔍 check your answer](../tree/6A_template_array_algo_foreach/examples/6A/array_algo/)  (or check the [diff](../commit/6A_template_array_algo_foreach))*

<br>


> [!NOTE]
> This works as long as they can unambiguously specified (this makes it tricky to pass an overloaded or template function, as the compiler won't be able to infer which one it is supposed to use from the immediate context). 


# Non-type template parameters

While template parameters are often used to represent a *type* (e.g. `double` or `int`), it is also possible to use *non-type* parameters, which commonly represent a fixed constant that is provided by the code at the point of use, and known at compile time. 

For example, we may wish to approximate the natural logarithm of $x$ using its Taylor expansion, up to some fixed number of terms $N$:

$$ \ln (1+x) \approx \sum_{n=1}^N (-1)^{(n+1)} \frac{x^n}{n} = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots $$

If $N$ is known at compile time, then we can write a template function to compute this value up to that number of terms:

```cpp
template <int N> double ln_1px (double x) 
{
  double val = 0.0;
  for (int n = 1; n <= N; n++)
    val += std::pow (-1.0, n+1) * std::pow (x, n) / n;
  return val;
}
```
which we can then use in our code like this:
```cpp
double x = 3.23;
...
double ln_x = ln_1px<10> (x);
```
Note that in this case, we need to provide the value of `N` explicitly at the point of the call, since there is no other way for the compiler to deduce its value otherwise.

You may be wondering why we may bother to do this. There are many reasons to use non-type template arguments, and we'll see further examples in the next sessions. But in this particular case, providing the number of terms `N` as a compile-time constant provides opportunities for the compiler to perform more aggressive optimisations, and hopefully produce more performant code. 

<br>

> ▶️ Write a small C++ program to compute the sine and cosine of a number provided as the first (and only) command-line argument. The computation should be done using the Taylor expansions shown below, and should be implemented as *template functions*, with the number of terms in the series provided as a *non-type template argument*, and the return type provided as a *type template argument*. 
>
> $$ \sin(x) = \sum_{n=0}^{N} \frac{(-1)^n}{(2n+1)!} x^{2n+1} $$
>
> $$ \cos(x) = \sum_{n=0}^{N} \frac{(-1)^n}{(2n)!} x^{2n} $$
>
> Both of these series require the computation of the factorial function, which should be implemented as an *inline function*.
> 
> *[🔍 check your answer](../blob/6A_template_sincos/examples/6A/sin_cos/sin_cos.cpp)*

<br>


# Template class methods

> [!NOTE]
> You will rarely need to declare template methods, and certainly won't be required to do so on this course. This section is included for completeness, for the motivated reader.

Member functions of a class can also be made into template functions, in much the same way. While this is less widely used, it can nonetheless be useful in certain situations. 

For example, consider the `Vector3D` class from [a previous session](((5B)-Operator-overloading-2)). At its simplest, this class looks like this:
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
We can also declare a method to add an array of 3 values to the current vector:
```cpp
class Vector3D {
  public:
    Vector3D() : m_data({ 0.0, 0.0, 0.0 }) { }

    double& operator[] (int n) { return m_data[n]; }
    const double& operator[] (int n) const { return m_data[n]; }

    void add (const std::array<double,3>& values) {
      m_data[0] += values[0];
      m_data[1] += values[1];
      m_data[2] += values[2];
    }

  private:
    std::array<double,3> m_data;
};
```
which we could then use as follows:
```cpp
Vector3D vec;
...
std::array<double,3> vals = { 0.1, 0.2, -0.3 };
...
vec.add (vals);
```

But what if we were provided with an array of `int`, or an array of `float`? Because the type doesn't match the type for the argument to the `add()` method, the compiler won't allow us to simply write:
```cpp
Vector3D vec;
...
std::array<int,3> vals = { 1, 2, -3 };
...
vec.add (vals);    // <- error: no function add() for argument of type std::array<int,3>
```
We could write additional function overloads for every type we wish to accept, but that will lead to a potentially massive amount of code duplication! Instead, we can declare this function as a template:
```cpp
class Vector3D {
  public:
    Vector3D() : m_data({ 0.0, 0.0, 0.0 }) { }

    double& operator[] (int n) { return m_data[n]; }
    const double& operator[] (int n) const { return m_data[n]; }

    template <typename X> void add (const std::array<X,3>& values) {
      m_data[0] += values[0];
      m_data[1] += values[1];
      m_data[2] += values[2];
    }

  private:
    std::array<double,3> m_data;
};
```
In the above, all we have done is insert `template <typename X>` in front of the member function declaration, and used `X` as the type in the `std::array` argument. We can now add a `std::array` of *any* (numeric) type to our `Vector3D`!



# Summary

- Template programming provides a way to write *generic* code, where some aspects of the code can be specified at the point of use, rather than when the function is declared.
- Template *functions* are functions where the *type* of one or more variables (typically, function arguments) is provided by the code making use of the function (at the point where the function is invoked), rather than in the original definition of the function. 
  - This allows us to write a single generic function that can be used for multiple different data types, rather than having to duplicate that functionality for each data type.
  - The generic type is specified within the `template <>` declaration prefix, and given a name at this point; this name will be replaced with the name of the required data type when the function is invoked.
- The compiler must be able to *deduce* the specific type(s) to be used for the function at the point where it is called; this is typically done by looking at the type of the arguments provided.
- It is possible to declare multiple argument types if necessary, or have multiple arguments with the same generic type.
- It is important to remember that the template function is not compiled when declared: the compiler cannot generate the code until it knows what types to generate it for. The compiler can only perform basic syntax checks at this point.
- For this reason, the full definition of template functions must (normally) be available to the code where the function is to be used (so that the compiler can at that point emit the corresponding code).
  - This means that the full definition of template functions must be available within the header (if declared within a header) &ndash; not in the matching `.cpp` file. 
  - This also implies that template functions are implicitly declared `inline` (in the modern C++ sense).
- In addition to template *type* parameters, it is also possible to declare template *non-type* parameters.
  - These typically reflect some compile-time constant that the user of the function is allowed to set themselves (rather than having been hard-coded into the function itself).
- Class member functions can also be declared as templates if necessary
