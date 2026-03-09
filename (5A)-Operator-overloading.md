[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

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
!x;    // <- true if x is zero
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

When the compiler encounters such an operator in use, it will internally replace it with the equivalent function call. For example, `!x` might be replaced with `is_false(x)`, which has been defined to have exactly the same effect. 

In fact, we could just as easily define such an operator as a standalone, non-member function, e.g.:
```cpp
bool is_false (const MyClass& obj);
```
*or* as a class member function or *method*:
```cpp
class Myclass {
  public: 
    ...
    bool is_false() const; 
    ...
};
```
Operator overloading can work with both variants (though the function *name* will have to match the expected naming convention for operators &ndash; more on that below). This means a call to `!x` might be replaced with `is_false(x)` (if we defined our negation operator using a standalone non-member function) or `x.is_false()` (if we defined our operator as a member function).


### Binary operators

*Binary* operators are so-called because they operate on two operands: left-hand side (LHS) and right-hand side (RHS). The operator sits *between* the operands. Examples of binary operators include:
```cpp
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
```cpp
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
Again, when the compiler encounters the use of this operator, it will replace it with the equivalent member function / method, for example `M.get(0,0);` (note that the function call operator *must* be declared as a member function).

> [!NOTE]
> Technically, the ternary operator `?:` ([introduced in an earlier session]((1B)-Variables,-data-types,-and-control-flow#the-ternary-operator)) is also an N-ary operator &ndash; but since it can't be overloaded, it won't be discussed any further here.


### Why bother with operator overloading?

The ability to define your own operators brings distinct benefits:

#### More expressive code

Imagine we need to update an existing matrix by adding to it the product of two other matrices of the same size. To illustrate, we have matrices $M$, $A$ & $B$, all already allocated to the same size and initialised with their intended contents. We need to perform this operation:

$$ M(i,j) = M(i,j) + A(i,j) * B(i,j) $$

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

There are some operations that require classes to have the relevant operations defined. Of note, IO stream operations (i.e. using our class with `std::cout` or `std::cin`) rely on the `<<` & `>>` operators, and we will only be able to use them directly if these are defined for our class.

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
    ...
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
Here, the name of the function call is `operator!`, which is a special form that the compiler will recognise as providing an implementation of the *logical negation* operator. This also relies on [function overloading]((2A)-Functions#function-overloading), which allows us to write as many variants of the `operator!()` function as we need, *provided* they all have distinct argument types.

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

We can also define the same operator as a class member function, otherwise known as a *method*. In fact, this is generally the recommended approach for unary operators:
```cpp
class MyClass {
  public:
    ...
    bool operator! () const { return !m_initialised; }
  private:
    int m_initialised;
    ...
};
```
Note that in this case, we do not need to provide an argument to the method: it is already a member of the class, and therefore already has access to the relevant instance's members. 

Note also that in contrast to the standalone case, the method is a class member and has access to private attributes. This means declaring operators as methods will typically be more flexible, allowing us to perform operations that might not be possible using our class's public interface. In the example above, the `operator!` method has access to the *private* attribute `m_initialised`, and so we do not require a separate public `is_ready()` method.


<br>

> ▶️ Go back to our `compute_mean` project, and overload the *logical negation* operator for the `Patient` class to check the validity of its content. It should return `true` if either of the patient ID string or the data vector are empty. 
> 
> Use this operator to validate the data for each patient before adding it to the `PatientDataList` in the `load_data()` function. Compile and run your code to validate its operation. 
> 
> **[Click here to access the initial project files](../tree/main/examples/5A/process_patient_data/)**
>
> *[🔍 check your answer](../tree/5A_negation_operator/examples/5A/process_patient_data/) (or check the [diff](../commit/5A_negation_operator))*

<br>



# Overloading the subscript operator

Another commonly-overloaded operator is the [subscript (square brackets) operator (`[]`)](https://www.geeksforgeeks.org/cpp/overloading-subscript-or-array-index-operator-in-c/). This time however, the operator is a *binary* operator: there are two operands: the container, and the index to the desired element. Moreover, the subscript operator cannot be implemented as a standalone non-member function: it must be implemented as a member function. Since the container object is the instance that the operator method is being invoked on, we don't need to provide it as an explicit argument &ndash; we only need to provide the index of the desired element. In this case, the operator should return a variable of the same type as the elements our class contains.

To illustrate, consider a class that contains a `std::vector` attribute (amongst other attributes), for example:
```cpp
class MyContainer {
  public:
    ...
  private:
    std::vector<double> m_data;
    ...
};
```

## Simple subscript operator: return by value

While we could add getter & setter methods to access the vector and/or its elements (and in many cases, that would be a perfectly sensible approach), we can instead decide to overload the subscript operator:
```cpp
class MyContainer {
  public:
    ...
    double operator[] (int i) const { return m_data[i]; }     // <- subscript operator

  private:
    std::vector<double> m_data;
    ...
};
```
This then allows us to use our class as if it was an array, for example:
```cpp
MyContainer V;
...
std::cout << "first element: " << V[0] << "\n";
```

Some notes about the above:
- It only makes sense to overload the subscript operator if our class somehow represent a *container*, whose elements can be indexed in a meaningful way.
- The subscript operator must be declared as a class member (method). It takes this specific form:
  ```cpp
  ElementType operator[] (int index);
  ```
  or:
  ```cpp
  ElementType operator[] (int index) const ;
  ```
  where `ElementType` is the type of the data stored in our class.


## More flexible subscript operator: return by reference

As written above, the subscript operator acts as a *getter*: it returns the value (by copy) of the specified element. This is why the operator is marked `const` in the example above: since we are returning a *copy*, there is no scope for the contents of our vector to be modified. 

However, our operator can also return a *reference*, which brings the following advantages:
- efficiency: if the elements stored are large, returning a reference is much cheaper than returning a full copy.
- ability to modify the element: returning a reference to the specific element in our vector means that its value can be modified by the invoking code (this mirrors [pass-by-reference for function arguments]((2A)-Functions#pass-by-reference): here, we are *returning* a reference).

This is what this would look like:
```cpp
class MyContainer {
  public:
    ...
    double& operator[] (int i) { return m_data[i]; }     // <- return a reference

  private:
    std::vector<double> m_data;
    ...
};
```
By returning a reference, the invoking code can now modify the value in place: any operations on the return value are no longer being applied to a *copy*, but to the *original variable*, which sits in our vector! This allows us to use our class like this:
```cpp
MyContainer V;
...
V[0] = 1.234;   // <- assign to a reference to the element in our vector
```

## Maintaining const-ness

Returning by reference is useful, but it introduces a problem if we are interacting with our class within a `const` context. For example (assume we have defined a `num_elements()` method for `MyContainer`):
```cpp
double get_average (const MyContainer& V) 
{
  double sum = 0.0;
  for (int n = 0; n < V.num_elements(); n++)
   sum += V[n];       // <- ERROR: operator[] is not const!
  return sum / V.num_elements();
}
```
The above code will not compile, since our container `V` is passed via a `const` reference, and the compiler must guarantee that `V` will therefore not be modified within `get_average()`. This means the compiler will not allow us to use any non-`const` methods of `MyContainer` within `get_average()`. But we have declared the `operator[]` method as non-`const`: we cannot use it here. Even though we can plainly see that the actual code to be executed will indeed not modify our container (we are not assigning to the elements of `V`), the compiler will not in general be able to inspect the implementation of our `operator[]` to verify this (remember, the method *definition* could be in a separate `cpp` file). 

For this to work, we need to declare our operator as a `const` method:
```cpp
class MyContainer {
  public:
    ...
    const double& operator[] (int i) const { return m_data[i]; }     // <- return a const reference

  private:
    std::vector<double> m_data;
    ...
};
```
Note that we now need to also return a `const` reference &ndash; the compiler will not allow us to return a non-`const` reference to one of our attributes if the method is marked `const`. 

When written like this, our class can now be used in our `get_average()` function. But we are now no longer able to assign to our elements:
```cpp
MyContainer V;
...
V[0] = 1.234;   // <- ERROR: V[0] returns a const reference: we can't assign to it!
```
How can we get around this? By defining *both* versions.

## const *and* non-const subscript operators

To allow operators such as the subscript operator (and other methods) to operate in both `const` and non-`const` environments, the C++ standard allows us to declare both versions:
```cpp
class MyContainer {
  public:
    ...
    const double& operator[] (int i) const { return m_data[i]; }  // <- used when object is const 
    double& operator[] (int i) { return m_data[i]; }              // <- used when object is non-const

  private:
    std::vector<double> m_data;
    ...
};
```
What this does is provide one version that will be used when the object that the method is invoked on is `const`, and another version that will be used when the object is not `const`. This is a common thing to do, and can also be applied to other methods if required. Very often, both methods are implemented identically &ndash; which may seem odd, but it does allow the two methods to work differently if appropriate.

> [!NOTE]
> The example above does not require the use of operator overloading: we can provide very similar functionality in other ways, for example:
> ```cpp
> class MyContainer {
>   public:
>     ...
>     double get_data (int i) const { return m_data[i]; }         // <- 'standard' getter method
>     void set_data (int i, double value) { m_data[i] = value; }  // <- 'standard' setter method
>
>     double& at (int i) { return m_data[i]; }  // <- return a reference to the specific element of the data vector
>     const double& at (int i) const { return m_data[i]; } // <- along with an equivalent const version
>
>     std::vector<double>& data () { return m_data; }  // <- return a reference to the data vector
>     const std::vector<double>& data () const { return m_data; } // <- along with an equivalent const version
>     ...
>   private:
>     std::vector<double> m_data;
>     ...
> };
> ```
> To illustrate what difference this makes, consider the following example, written using our overloaded subscript operator, and what this would look like using each of our alternative approaches:
> ```cpp
> MyContainer V;
> ...
> V[0] += 1.3;                          // <- using subscript operator
> V.set_data (0, v.get_data(0)+1.3);    // <- using getter / setter
> V.at(0) += 1.3;      // <- using at() methods (most similar to subscript operator approach)
> V.data()[0] += 1.3;  // <- using data() methods 
> ```
> Clearly, the subscript operator approach is the most concise, and assuming it makes sense for `MyContainer` to have a subscript operator, also the most expressive. 

<br>

> [!WARNING]
> It may be tempting to use operator overloading everywhere, but it is best used sparingly, and only in situations where it makes sense. 
>
> For example, look back at [our `Student` class]((4A)-User-defined-data-types:-struct,-enum,-type-aliases#defining-methods-outside-the-class-declaration): we had added an attribute to hold the list of module marks, weights and module names (a `std::vector<ModuleMark>`). We could easily overload the subscript operator to return an element of this vector, but this is probably not a good idea: given an object of type `Student`, other developers not familiar with our code will likely struggle to understand what we mean by e.g.:
> ```cpp
> current_student[0].mark
> ```
> In such a situation, it is likely better to use a named method to access the module marks. For example, a method named `module(int index)` could be used instead, allowing us to write the equivalent statement as:
> ```cpp
> current_student.module(0).mark
> ```
> Which version do you think is the most easily understood and expressive? 


<br>

> ▶️ Carrying on with our `compute_mean` project, replace the `PatientDataList` type alias with a class of the same name, with a `std::vector<PatientData>` as a private attribute. Add public methods to query the number of patients in the list, overload the *logical negation* operator to return `true` if the list is empty, and overload the *subscript* operator to access the data for a given patient. The class should not allow its data to be modified once initialised. 
> 
> Use this class as the return value of the `load_data()` function. Compile and run your code to validate its operation. 
> 
> *[🔍 check your answer](../tree/5A_subscript_operator/examples/5A/process_patient_data/) (or check the [diff](../commit/5A_subscript_operator))*

<br>

# Overloading the stream insertion operator

The stream insertion operator (`<<`) is also commonly overloaded as it can be used to output a formatted version of our class. This can be useful for debugging and other purposes.

Again, it is a *binary operator*, as there are two operands: the stream and the object being inserted. The object to be fed into the stream is on the *right-hand side* of the operator. This means this operator cannot be a member function of our class &ndash; but we also can't simply add it as a member of the stream class!

This operator is therefore best written as a standalone, non-member function, which overloads the stream insertion operator. For a class called `MyClass`, this is what it will typically looks like:
```cpp
std::ostream& operator<< (std::ostream& stream, const MyClass& obj);
```
As before, this looks like a regular function, but with the special name `operator<<`. It takes two arguments:

- the stream object (as a non-`const` reference)
  - we use the `std::ostream` class, which is the *base class* for all *output* streams (this will make more sense when we cover inheritance). This means our method will work with `std::cout` and file output streams (which are of type `std::ofstream`, and *derive* from the `std::ostream` base class). 
  - we take a non-`const` reference since pushing data into the stream will clearly *modify* the stream.
- the object to be inserted (typically as a `const` reference)
  - here, we use our `MyClass` class to illustrate

It returns a *reference* to the stream that was originally provided as the first argument. This allows insertion statements to be daisy-chained one after the other, by evaluating left-to-right. To illustrate, the statement below involves 3 nested evaluations of the stream insertion operator:
```cpp
 stream << "Image is " << image  << "\n";
╰─────────────────────╯
           ⇓
        stream         << image << "\n";
       ╰───────────────────────╯
                   ⇓
                stream        << "\n";
```
The first stage to be evaluated is `stream << "Image is "`, which returns a reference to `stream`. This means we can immediately use it as the LHS operand for the next stage, and so on until the end of the statement.

## How is this implemented?

To illustrate how to overload the stream insertion operator, consider the following simple class to represent a 2D vector:
```cpp
class Vector2D {
  public:
    double operator[](int i) const { return m_vec[i]; }
    double& operator[](int i) { return m_vec[i]; }

  private:
    std::array<double,2> m_vec;
};
```
We want to be able to feed an object of type `Vector2D` in statements such as, for example:
```cpp
Vector2D v;
...
std::cout << "vector is set to " << v << " - starting processing...\n";
```
which should produce output in the form:
```
vector is set to (1.2,2) - starting processing...
```

We can do this by writing this code:
```cpp
std::ostream& operator<< (std::ostream& stream, const Vector2D& vec)
{
  stream << "(" << vec[0] << "," << vec[1] << ")";
  return stream;
}
```
Note that this needs to occur *after* the `Vector2D` class has been declared.

<br>

> ▶️ Modify the code for [our `Student` class]((4A)-User-defined-data-types:-struct,-enum,-type-aliases#defining-methods-outside-the-class-declaration) to overload the stream insertion operator for the `Student` class, so that it can be used to print out the information about the student to the terminal, in the same format as with the current code.
> 
> Use this operator in the `main()` function. Compile and run your code to validate its operation. 
>
> **[Click here to access the initial project files](../tree/main/examples/5A/student_class/)**
>
> *[🔍 check your answer](../tree/5A_student_insertion_operator/examples/5A/student_class/) (or check the [diff](../commit/5A_student_insertion_operator))*

<br>



## Friend functions

In the previous example, it was possible to define an independent function for the insertion operator because we could rely on the existing public `const` methods of the class to perform what was required. But what if our operator requires access to *private* members? Many operators can be declared as member functions, but not all &ndash; including the stream operators. 

To handle such cases, the `friend` keyword can be used to declare that an otherwise non-member function (or class) can access private members of our class. The example below should illustrate how this is done:
```cpp
class Vector2D {
  public:
    ...
    friend std::ostream& operator<< (std::ostream& stream, const Vector2D& v);
};
```
Note that:
- We need to place the declaration of our function *within the scope of the class*.
- The `friend` keyword is placed at the front of the declaration.
- The full definition can be provided at the point of declaration (in which case it is implicitly declared `inline`), or elsewhere as any other regular function.
- Private members of the class can now be accessed within the `friend` function.

We can define the function immediately at the point of declaration:
```cpp
class Vector2D {
  public:
    ...
    friend std::ostream& operator<< (std::ostream& stream, const Vector2D& v) 
    {
      // note: we can access private members directly:
      stream << "(" << v.m_vec[0] << "," << v.m_vec[1] << ")";
      return stream;
    }
};
```

Alternatively, we can place the definition elsewhere in the code, for example in a separate `cpp` file:

**in `vector2d.h`:**
```cpp
class Vector2D {
  public:
    ...
    friend std::ostream& operator<< (std::ostream& stream, const Vector2D& v);
};
```

**`vector2d.cpp`:**
```cpp
#include "vector2d.h"

std::ostream& operator<< (std::ostream& stream, const Vector2D& v) {
  stream << "(" << v.m_vec[0] << "," << v.m_vec[1] << ")"; 
  return stream;
}
```



It is not unusual to declare the insertion and extraction operators as `friend` functions as they sometimes need access to private members, and cannot be explicit members of the class. In the example above, there is in fact no need to declare the insertion operator as a `friend`, as the class already provides public methods that allows us to do what is needed:
```cpp
// this version uses the public operator[] method, and does not need to be declared as a friend:
std::ostream& operator<< (std::ostream& stream, const Vector2D& v) {
  stream << "(" << v[0] << "," << v[1] << ")";
  return stream;
}
```

Note that any function or class can be declared as a `friend`. However, the general recommendation is to only use the `friend` keyword when there is no other alternative. For example, the [C++ FAQ states](https://isocpp.org/wiki/faq/friends#member-vs-friend-fns): *"Use a member when you can, and a `friend` when you have to"*.


<br>

> ▶️ Modify the stream insertion operator code you wrote in the previous [`Student` class]((4A)-User-defined-data-types:-struct,-enum,-type-aliases#defining-methods-outside-the-class-declaration) example, extending its functionality to also print out the list of modules taken, including their description, score, and weighting &ndash; without adding any public methods to the `Student` class.
> 
> Compile and run your code to validate its operation. 
>
> *[🔍 check your answer](../tree/5A_student_friend_insertion_operator/examples/5A/student_class/) (or check the [diff](../commit/5A_student_friend_insertion_operator))*

<br>


# Overloading the function call operator 

Another commonly overloaded operator is the [function call operator](https://www.geeksforgeeks.org/cpp/overloading-of-function-call-operator-in-cpp/), which allows us to define what happens when we *call* our object as if it was a function. For example, we could have a class that represents a complex algorithm, with multiple tunable parameters, which we can then invoke on some input data to be processed. We might want the code to look like this at the point of use:
```cpp
ComplexAlgorithm process (...);                            // <- construct an instance of our algorithm
process.initialise (max_iterations, step_size, tolerance); // <- perform additional setting up as required

// now process every item of data in our dataset:
for (const auto& item : dataset) 
  process (item);     // <- we can invoke our algorithm using the object's function call operator
```
The code above is an example of a [function object](https://en.wikipedia.org/wiki/Function_object), which is a widely used way of declaring a function-like object that also carries additional attributes (e.g. tuning parameters, etc.). We will see an example of this shortly.

Again, what actually happens is that the compiler substitutes the operator invocation with an appropriately named *method* call: `process(item)` might be converted to `process.compute (item)`. In fact, the example above could easily have been written *without* overloading the function call operator, but using a regular method instead &ndash; and this will often be just as (if not more) expressive. For example, we could have written the code sample above as:
```cpp
ComplexAlgorithm algorithm (...);
algorithm.initialise (max_iterations, step_size, tolerance);

for (const auto& item : dataset) 
  algorithm.run (item);     // <- here, we decided to use a named method called 'run()'
```

Overloading the function call operator is sometimes (but by no means always) more elegant, more expressive, and/or more intuitive than a named method. In other cases, we might need to define this operator because we want to pass our object to other parts of the code (template functions for example) that expect this operator to be defined (we will see examples of this in the context of STL algorithms shortly).


## How is this implemented?

The function call operator is a N-ary operator, and can have as many arguments of whichever type we need, and return an variable of any type. It must however be declared as a member function. We can also have different overloaded versions of the operator, subject to the usual rules regarding function overloading: the different variants must be unambiguously distinct in terms of the number and/or types of their arguments. 

This is how this method is declared:
```cpp
class Image {
  public:
    ...
    int operator() (int x, int y) const;
    ...
};
```
As you can see, overloading this operator is just like declaring any regular member function (*method*), but just making sure it has the special name `operator()` &ndash; that's it!

When using the class, we can use the operator like this:
```cpp
Image input = load_image (...);

auto value = input (x,y);
```
The above example demonstrates another potential use for the function call operator: as an alternative to the subscript operator for multidimensional containers (such as images or matrices). 


## `const` and non-`const` variants

As was the case for the subscript operator, it is possible to declare both `const` and non-`const` variants of this operator, which will (as before) be used when the object the operator is used with is `const` and not `const` respectively. When used as a multi-dimensional subscript operator, this allows us to return by reference, and thereby use this operator to modify the values in the object:
```cpp
class Image {
  public:
    ...
    int operator() (int x, int y) const;   // <- we could also return `const int&` with the same effect
    int& operator() (int x, int y);        // <- non-const version return a modifiable reference
    ...
};
```
This means we could use our `Image` class like this:
```cpp
Image input = load_image (...);

// we can now assign values via the function call operator:
input(0,0) = 0;
input(0,1) = 0;
input(0,2) = 0;
...
```

<br>

> ▶️ Create a new program to perform simple 3×3 matrix operations. In this program, declare a class called `Matrix` to store a fixed-sized 2D array of values of type `float`. Provide methods to query the number of rows and columns (which should both return the value 3). Overload the function call operator (both `const` and non-`const` versions) to accept two integer arguments corresponding to the `(i,j)` indices of the desired element in the matrix, returning (a reference to) the correponding element of the matrix. 
>
> Overload the stream insertion operator for the `Matrix` class to display the contents of the matrix.
>
> Write a separate function to compute the [determinant of a 3×3 matrix](https://www.mathsisfun.com/algebra/matrix-determinant.html), which takes an object of type `Matrix` by `const`-reference, and returns the determinant as a variable of type `float`.
> 
> In `main()`, use this functionality to initialise a Matrix containing the following content:
> ```
> 1.0 2.3 1.5
> 2.3 1.0 0.5
> 1.5 0.5 1.0
> ```
> then print the matrix to terminal to verify its contents. Finally, use your function to compute its determinant, and print it to terminal (answer should be 0.62).
>
> *[🔍 check your answer](../tree/5A_matrix_class/examples/5A/matrix/)*

<br>

> ▶️ Create a new program to declare a vector of integer values, initialised to values computed as $`n^2 \bmod 97`$ (where $`\bmod 97`$ means remainder after division by 97) for $n = { 1,2, \cdots, 30 }$. 
>
> Overload the stream insertion operator for objects of type `std::vector<int>` so that it prints out the values in the vector as a space-separated list, all on the same line. Use this operator to print out the values in your vector to the terminal. At this point, your output should look like this:
> ```
> initial list: 1 4 9 16 25 36 49 64 81 3 24 47 72 2 31 62 95 33 70 12 53 96 44 91 43 94 50 8 65 27
> ```
> Use the STL `std::sort()` method to sort the vector in ascending order, and print the resulting values to terminal.
> 
> Write a function called `comp()` that takes two integer arguments, and returns a `bool` set to `true` if the first argument is greater than the second, `false` otherwise (this type of function is called a [predicate](https://www.geeksforgeeks.org/engineering-mathematics/mathematic-logic-predicates-quantifiers/)). Use this function to sort your list in reverse order by passing your `comp()` function as the third argument to `std::sort()`, and print the resulting values to terminal.
>
> Sort the list in order of absolute distance to the number 67 (we'll call this number the *anchor*). To do this, declare a class to represent a *function object*, with a single integer attribute to hold the anchor, whose value can be set in the class constructor. Overload the *function call* operator for your function object, which should accept two integer arguments and return `true` if the first argument is closest to the anchor value, and `false` otherwise. Use your function object, initialised to the value 67, by passing it as the third argument to the `std::sort()` function to sort the list as desired, and print the resulting values to the terminal.
>
> *[🔍 check your answer](../blob/5A_sort_function_object/examples/5A/sort_function_object/main.cpp)*

<br>



# Summary

- Operator overloading allows us to define what standard operators do when applied to our class. This can be used to:
  - improve readability.
  - allow use of certain operations (e.g. writing out through `std::cout`).
  - make our class compatible with STL algorithms.
- Operator overloading should only be used where it makes sense and make the code more intuitive. Do not define operators in ways that are not aligned with their standard meaning.
- Operators can be declared as *member* or *non-member* functions, depending on the operator and the type of its operands
- `const` and non-`const` versions of the same operator can be provided, which will be used when the object they are invoked on is itself `const` or not `const` respectively. 
- The subscript operator (`[]`) can be used to make our class behave like an *array*, and must be declared as a *member function*.
- The stream insertion operator (`<<`) allows us to use our class with `std::cout` and output file streams. It can only be declared as a standalone non-member function.
- If a non-member operator (or other function) cannot operate using the class' public interface, and requires access to private members, this can be achieved by declaring the function as a `friend` of the class.
- The function call operator (`()`) can be used to make the object behave like a function. This can be used to:
  - allow multidimensional indexing, since the subscript operator only allows a single index (until C++20).
  - create *function objects* that can be passed as an argument to STL algorithms or other template functions.
