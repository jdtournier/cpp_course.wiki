# ⚠️ UNDER CONSTRUCTION ⚠️

---

---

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
> *[🔍 check your answer](../tree/5A_vector3D/examples/5A/vector3d/) (or check the [diff](../commit/5A_vector3D))*

<br>

In this session, we'll cover the comparison and arithmetic operators.

# Overloading the comparison operators

## The equality operator

The equality operator (`==`) is a binary operator that does not modify its operands, and returns `true` is the two operands are equivalent. As with constructors and destructors, it is possible to explicitly request a default equality operator using the `= default;` syntax. In contrast to the constructor and destructor however, this operator is not *implicitly* declared (in most circumstances); if you wish to use the default implementation, you need to explicitly request it (using `= default`). 

The default version of the equality operator essentially goes through each class member and uses its equality operator: if *all* members evaluate as equal, the class as a whole evaluates as equal. Most of the time, this is exactly what we want, in which case we can eclare it as `= default;`.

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

But we can also define it differently if necessary. For example, we may have some 'dummy' variables in the class that shouldn't be taken into account when checking for equality. Or we may have a class that represents an angle, and we want to allow for example 350° to evaluate as equal to -10°.

<br>

> ▶️ Modify your Vector3D class to ensure it has a valid equality operator. Add code to check that it works as expected in your `main()` function. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_equality_operator/examples/5A/vector3d/) (or check the [diff](../commit/5B_vector3D_equality_operator))*

<br>


### Using different types of operands

The equality operator can be defined to check for equality between different *types* of operands. For example, we might have another vector class that stores its data as `float` or `int`: testing for equality would be equally valid in this case. 

To do this, we simply need to provide the desired types for the LHS and RHS operands. However, when declaring the operator as a member function, the LHS will always be of our class type. There is no such restriction when declaring it as non-member function.

<br>

> ▶️ Add two more equality operators for your Vector3D class, where the LHS or RHS respectively have type `double`, to allow users to check whether all elements have been set to the same single value. It should return `true` if all elements of `Vector3D` are equal to the value specified. Add code to check that it works as expected in your `main()` function. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_other_equality_operator/examples/5A/vector3d/) (or check the [diff](../commit/5B_vector3D_other_equality_operator))*

<br>

> [!TIP]
> You can often write operators in terms of other operators. For example, remember that `v==d` should return the same as `d==v`.

## The inequality operator

The inequality operator can be overloaded in exactly the same way as the equality operator &ndash; you just need to use the name `operator!=`. 

However, since C++20, you typically don't need to do this as the compiler will implicitly rewrite statements such as `x!=y` as `!(x==y)` *if the equality operator has already been overloaded* (note that it does this by rewriting the code at the point of use, rather than actually declaring the inequality operator).

<br>

> ▶️ You should have 3 equality operators for your class, so the compiler should already be able to handle `!=` operations (remember we are using the C++20 version of the standard). Add code in your `main()` function to verify that that the matching inequality operations do indeed work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_inequality_operator/examples/5A/vector3d/) (or check the [diff](../commit/5B_vector3D_inequality_operator))*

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
> Add code in your `main()` function to verify that that these operators work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_relational_operators/examples/5A/vector3d/) (or check the [diff](../commit/5B_vector3D_relational_operators))*

<br>

> [!NOTE]
> The way the comparisons above are implemented is for *illustrative purposes only*. There is no unambiguous way to compare vectors like this. We might consider a vector to be greater than another if its length is greater, or we could use [lexicographic ordering](https://www.pythonmorsels.com/lexicographical-ordering/). There is no single, universally agreed definition of what less-than means when comparing two vectors, or comparing a vector to a number. 
>
> This is an example of how operators can be abused to perform operations that are not aligned with other peoples understanding of the meaning of that operator. In practice, an implementation of a 3D vector class would most likely *not* provide operator overloads for these comparisons.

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
> Add code in your `main()` function to verify that that these operators work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_addition/examples/5A/vector3d/) (or check the [diff](../commit/5B_vector3D_addition))*

<br>

### Using different types of operands

As was the case with the equality operator, we can also overload the arithmetic operators to handle operations where the LHS & RHS have different types. As before, all we need to do is to provide the appropriate types as LHS & RHS. In this case, it really makes sense to write these operators as non-member functions, as this allows us to use different types as the LHS.

<br>

> ▶️ Add all the addition, subtraction, multiplication and division operators (`+`, `-`, `*`, `/`) to your `Vector3D` class, to handle operations between objects of type `Vector3D` and `double`, for both cases where the `double` is on the LHS or RHS.
>
> Add code in your `main()` function to verify that that these operators work as expected. Compile and run your program.
> 
> *[🔍 check your answer](../tree/5B_vector3D_arithmetic_double/examples/5A/vector3d/) (or check the [diff](../commit/5B_vector3D_arithmetic_double))*

<br>


- Unary Operators: Overloading operators like prefix/postfix increment (`++`) and decrement (`--`).
- Distinguishing the syntax for prefix (`operator++()`) and postfix (`operator++(int)`).


