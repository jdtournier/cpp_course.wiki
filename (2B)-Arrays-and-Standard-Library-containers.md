[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

To solve programming problems, it is rarely sufficient to use simple variables that can only hold a single value. Most of the time, a program of any complexity will need to store an *array*, *vector*, or *list* of numbers or other variables. In this session, we will introduce [C-style arrays](https://www.geeksforgeeks.org/cpp/cpp-arrays/) (even though their use is strongly discouraged in modern C++), which will also require an introduction to [pointers](https://www.codecademy.com/article/cpp-pointers). We will then introduce the modern alternatives: [`std::array`](https://www.geeksforgeeks.org/cpp/stdarray-in-cpp/), [`std::vector`](https://www.geeksforgeeks.org/cpp/vector-in-cpp-stl/), and [`std::string`](https://www.geeksforgeeks.org/cpp/stdstring-class-in-c/). 


# C-style arrays

A C-style array is a data structure used to store a sequence of values of the same type inside a contiguous block of memory. The values are commonly referred to as *elements*. 

> [!NOTE]
> While these types of arrays are not recommended in modern C++, you will most likely encounter them in existing code, which is why we will introduce them on this course. In your own code, please use the more modern alternatives that we will introduce later in this session.

## Declaring an array

In general, the basic syntax to declare an array is:
```cpp
dataType arrayName[arraySize];
```

For example we could define an array of 10 integers as follows: 

```cpp
int myIntArray[10];
```

or an array of 4 `floats` as

```cpp
float myFloatArray[4];
```

These two instructions create two arrays called `myIntArray` and `myFloatArray` capable of storing, respectively, 10 integers and 4 floats in consecutive memory locations.

Defining an array in C++ does not mean that its elements are initialised: for plain old data types such as `int` or `float`, their values will be undefined until we initialise them. More complex data types are [default constructed]((4B)-Basics-of-Object-Oriented-Programming:-classes#the-default-constructor) (we will cover what this means in later sessions).

## Array Size 

A key limitation of C-style arrays is that their size must be known at compile time. In other words, **the compiler must know the number of elements in advance.** These are therefore referred to as *fixed sized arrays*.

✅ Valid:
```cpp
const int N = 10;
float samples[N];
```
 ❌ Invalid:
```cpp
int n;
std::cin >> n;
float samples[n];   // ❌ not allowed in standard C++
```

Once the array has been initialised, it is generally not possible to query its size &ndash; that information would need to be provided separately to any code that needs to know the size of the array (either by hard-coding the known size, or by storing it in a separate variable or function argument).

## Initialization Methods

Arrays can be initialized in several ways:

1. **Initialization at declaration**

    The initial values can be listed inside braces (`{}`) when the array is declared:

    ```cpp
    int primes[5] = {2, 3, 5, 7, 11};
    ```
    The array has 5 elements, all provided by the initializer list.

2. **Partial initialization**
    ```cpp
    int primes[5] = {2, 3, 5};  // size is 5, even though only 3 elements are explicitly initialised
    ```
    The values will be assigned sequentially. The first element (index 0) will be 2, second will be 3, and so on. The remaining elements are automatically initialised to zero: This is called *partial initialization*.
    
    Note that we can also initialise with empty braces, in which case all elements will be initialised to zero:
    ```cpp
    int primes[5] = {};    // size is 5, all elements set to zero
    ```

3.  **Omitting the size during initialization**

    The compiler can infer the size of the array from the initializer list:
    ```cpp
    int primes[] = {2, 3, 5, 7, 11};  // size is 5
    ```
  
## Accessing elements

Once an array has been declared, we can only access and assign to individual elements, not the array as a whole. We can read or modify its elements using the [subscript operator](https://learn.microsoft.com/en-us/cpp/cpp/subscript-operator) (`[]`), which takes an integer index.

For example:
```cpp
int myIntArray[10];

myIntArray[0] = 7;  // assign the value 7 to the first element 
myIntArray[1] = 5;  // assign the value 5 to the second element
```

```cpp
int number = myIntArray[1];   // assign the value stored in myIntArray[1] to the variable number
                              // (number now stores the value 5)
```

> [!IMPORTANT] 
> **C++ does not perform automatic bounds checking.**
> 
> Accessing elements outside the valid index range leads to [undefined behaviour](https://www.geeksforgeeks.org/cpp/undefined-behavior-c-cpp/) and often causes runtime errors and crashes. This is called a [buffer overflow](https://en.wikipedia.org/wiki/Buffer_overflow), and can be a [serious security flaw](https://www.veracode.com/security/buffer-overflow/): indeed, buffer overflows are [commonly exploited by hackers in computer attacks](https://www.theregister.com/2023/06/29/cwe_top_25_2023/)!

### Zero-Based Indexing

You will have noted in the example above that C++ arrays use [zero-based indexing](https://en.wikipedia.org/wiki/Zero-based_numbering). This means:

- the first element is at index 0
- the last element is at index *arraySize* - 1

For example, if we have an array of 5 integers: 
```cpp
int myArray[5]
```
Valid indices are: 0, 1, 2, 3, 4

Trying to access elements outside of these bounds, for example:
```cpp
int x = myArray[5];  // Out of bounds access! 
int y = myArray[-1]; // The value returned could be anything, or the program might crash
```
are examples of buffer overflow and underflow respectively. As mentioned above, this will lead to [undefined behaviour](https://www.geeksforgeeks.org/cpp/undefined-behavior-c-cpp/): at this point, anything can happen! We might not notice anything for a while, or we may see some unexpected results, or the program may crash (typically with a [segmentation fault](https://en.wikipedia.org/wiki/Segmentation_fault) error).


## Looping over arrays

Programs often need to process every element in an array, which is typically done using a [loop]((1B)-Variables,-data-types,-and-control-flow#looping-statements). Among all loop types, the [`for` loop]((1B)-Variables,-data-types,-and-control-flow#the-for-loop) is the most common and convenient when working with arrays.

When using a regular `for` loop, it is common to declare an index variable (often called simply `i` or `n`), and increment that variable for each iteration of the loop, until the index reaches the end of the array. For example:
```cpp
int scores[5] = {10, 20, 30, 40, 50};

for (int i = 0; i < 5; i++) {
    std::cout << "Element " << i << ": " << scores[i] << "\n";
}
```

### Range-based `for` loop

While the regular `for` loop is effective, The C++11 standard introduced a more modern, more convenient, and somewhat safer alternative: the [range-based `for` loop](). Its use is encouraged in modern C++ to enhance readability and safety. 

Its syntax takes this form:
```cpp
for (int value : scores) {
    std::cout << value << "\n";
}
```
In this case, the contents of the brackets after the `for` keyword differ substantially: we first declare a variable that will hold each element in turn, for each iteration. This variable should be of a type compatible with the elements stored in the array (an `int` in this case). We then have a colon (`:`) followed by the container (array) that we wish to loop over. The body of the `for` loop (the contents within the braces `{}`) will then be executed for each element, with the value of each element available in the variable we declared (`value` in the example above). 

We can read this as: for each element in `scores`, copy the element into the `int` variable `value` and execute the body of the loop.

#### The `auto` keyword

We introduced the [`auto` keyword]((1B)-Variables,-data-types,-and-control-flow#the-auto-keyword) in an earlier session, as a way of allowing the compiler to deduce the type we need from the context. This is often used with range-based `for` loops, for example:
```cpp
for (auto value : scores) {
    std::cout << value << "\n";
}
```
Here, the compiler can deduce that the appropriate type for `value` must be `int`, since that is the type of the elements stored in `scores`.

This has the advantage that we do not need to know what types of elements are stored in the array, we can leave the compiler to work this out for us. In the example above, there is no great benefit to doing this, but it becomes very useful when storing more complex types in our arrays or containers!

### When to use a regular or range-based `for` loop

The range-based `for` loop is the preferred style whenever the index is not required. It is cleaner and more expressive, and there is no manual index handling, hence less scope for out of bounds errors. It is guaranteed to run one iteration per element, reducing the scope for buffer overflow and/or underflow.

However, in many cases we also need to know the index itself (i.e. the position of each element in the array). In such cases, it is not possible to use the range-based `for` loop, and we will need to revert back to the regular `for` loop.


## Exercises

<br>

> ▶️ Write a C++ program that:
> 1. declares an array of 9 integers,
> 2. initialises it using a braced initializer list with numbers {1..9},
> 3. uses a `for` loop to print each element and its index,
> 4. uses a range-based `for` loop to compute and print the sum of all elements.
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/1d_array/main.cpp)*
>
<br>


## Multi-dimensional arrays

In addition to one-dimensional arrays, we can create [multidimensional C-style arrays](https://www.geeksforgeeks.org/c/multidimensional-arrays-in-c/), which are useful for representing data arranged in rows and columns (2D), or even higher-dimensional structures. The most common case is the two-dimensional array, which you can think of as a table or matrix.

### Declaring a 2D array

The syntax to declare a 2D C-style array is an extension of the one-dimensional case where we simply add a second dimension. For example, we can declare a 3×4 matrix of integers as:
```cpp
int matrix[3][4];
```
In essence, this declares an array of arrays. In the example above, `matrix` is an array of size 3, where each element is itself an array of size 4. This therefore creates a 3×4 table of integers (3 rows and 4 columns):
```cpp
Row 0: [][][][]
Row 1: [][][][]
Row 2: [][][][]
```
> [!NOTE]
> As with 1D arrays, the dimensions need to be known at compile time.

### Initializing a 2D array

We can use the same notation used for 1D Array and provide the values within nested braces such as:
```cpp
int matrix[2][3] = {
  {1, 2, 3},
  {4, 5, 6}
};
```
The storage order is [row-major](https://www.geeksforgeeks.org/dsa/row-major-order-and-column-major-order/), meaning that the elements are stored in memory row by row in a sequence. For the previous example this means that the elements of the multidimensional array `matrix` will be laid out in memory in this order:
```cpp 
1 2 3 4 5 6
```
In other words, the first row (1, 2, 3) followed by the second row (4, 5, 6).

We can also omit one set of braces, in which case the elements will be initialised in memory order (again, row by row): 

```cpp
int matrix[2][3] = {1, 2, 3, 4, 5, 6};
```

We can also omit the first dimension and let the compiler deduce it from the initialiser list:
```cpp
int matrix[][3] = {
  {1, 2, 3}
  {4, 5, 6}
};
```
or 
```cpp
int matrix[][3] = {1, 2, 3, 4, 5, 6};
```

> [!NOTE] 
> The second dimension cannot be omitted — even if you provide all the values!


### Accessing Elements

Elements of multidimensional arrays can also be accessed using the subscript operator, but this time we need two of them: one to specify the row and the other to specify the column:

```cpp
matrix[0][1] = 10;          // <- assign the value 10 to the element in row 0, column 1
int number= matrix[2][0];   // <- assign the value at row 2, column 0 to the variable number  
```
We have the same index rules as with 1D arrays:
- Rows go from 0 to *Nrows*-1
- Columns go from 0 to *Ncolumns* - 1
- Accessing outside these ranges leads to [undefined behaviour](https://www.geeksforgeeks.org/cpp/undefined-behavior-c-cpp/) (see above).

### Iterating over a 2D array

Typically, two nested `for` loops are used: the outer loop iterates over the rows, and the inner loop iterates over the columns within each row.

```cpp
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

for (int i = 0; i < 2; ++i) {          // <- loop over rows
    for (int j = 0; j < 3; ++j) {      // <- loop over columns
        std::cout << matrix[i][j] << " ";
    }
    std::cout << "\n";     // <- insert a new line after each row
}
```
Output:
```cpp
1 2 3
4 5 6
```

Range-based `for` loops also work, since a multidimensional array is an array of arrays. Here, the `auto` keyword comes in handy:

```cpp
for (auto& row : matrix) {     // <- loop over rows
    for (int value : row) {    // <- loop over elements inside the row
        std::cout << value << " ";
    }
    std::cout << "\n";
}
```
The outer loop iterates over all the rows of the `matrix`: the element `matrix[0]` is itself an array of 3 `int` elements (as is `matrix[1]` and `matrix[2]`). Therefore, with the outer loop:
```cpp
for (auto& row : matrix)
```
we iterate *once per row*, not once per element as was the case for the 1D array. That means `row` is itself an array (of 3 `int` elements), and we can use another *inner* `for` loop to access each individual integer.

> [!NOTE]
> You may have noticed the use of the ampersand (`&`) after the `auto` keyword in the above example. This is used to signal that `row` should be a *reference* to the corresponding element, rather than a *copy*. This is more efficient as it avoids needless copies of the entire row of data (and is also necessary in this case due to the idiosyncrasies of C-style arrays...). 
>
> This is in fact how range-based `for` loop are often used: it is very common to use a `const` reference when we know we have no intention of modifying the contents:
> ```cpp
> for (const auto& row : matrix) {  // <- capture each element by const reference
>     for (int value : row) {       // <- here, we can still capture each element by copy since an int is small
>         std::cout << value << " ";
>     }
>     std::cout << "\n";
> }
> ```




<br>

> ▶️ Write a C++ program that:
> 1. declares a 3×3 array of integers,
> 2. initializes it with values from 1 to 9,
> 3. uses nested `for` loops to print the matrix in a 3×3 layout,
> 4. computes the sum and the average of all elements using a range-based `for` loop,
> 5. prints the average and sum on the terminal.
> 
> *[🔍 check your answer](../blob/2B_answers/examples/2B/2d_array/main.cpp)*

<br>

## Pointers

So far, we have only handled simple variables (such as `int`, `char`, etc): each variable refers to a storage location in a well-defined area of the computer's memory, where we can store a value of the specified data type. Crucially, we can associate a *name* with that variable. For example: 
```cpp
int x = 10; 
```
Here, the variable `x` is the name we have given to a *memory location* that currently holds an integer of type `int` set to the value 10. We access the value stored in `x` simply by using the variable’s name.

However, there are other ways of accessing a value stored in memory than via the variable name. One such way is by providing its *location in memory* &ndash; otherwise known as its [memory address](https://en.wikipedia.org/wiki/Memory_address) (or simply *address*). 

To understand what this means, think of memory as a very large 1-dimensional array of numbers (stored as individual 8-bit integers (aka [bytes](https://en.wikipedia.org/wiki/Byte)). A variable of type `int` (typically) takes up 32 bits, or 4 bytes, and could be stored anywhere in memory. The *address* of our `int` variable is the integer *index* in the memory array where we can find the first byte of our 4-byte integer (this can be a very large number, given how much memory modern computers have access to!). To illustrate:
```
                 address of x = 13487234 (for example)
MEMORY:                     ↓
... d641b172e0747349e94e6fbd000a6915ca4990b2f8cbc1e205813aba0ead50ec761b ...
                           ╰────╯
                            x=10  (the decimal value 10 = 000a in hexadecimal)
```

**A [pointer](https://en.wikipedia.org/wiki/Pointer_%28computer_programming%29) is a special type of variable that stores the memory address of another variable.**

In the example above, we could declare a pointer to `x`, which would hold the value 13487234 (the memory address of `x`).

In other words:

- A normal variable is the *name* we have given to a memory location holding a value of some known type (e.g. `int`).
- A pointer is a special variable that stores the *address* of a memory location holding a value of some known type.

Just like ordinary variables, pointer variables still have an associated type: for example, a variable may have the type ‘pointer to an int’, or ‘pointer to a char’. Pointers are defined by putting the `*` symbol after the variable type in the variable declaration.

For example, the following are all valid pointer declarations:
```cpp
int* p1;    // <- pointer to an 'int' value
char* cp;   // <- pointer to a 'char' value
```
> [!NOTE]
> You will come across different way of declaring pointers in terms of where the space is placed. To illustrate, both of these are equivalent:
> ```cpp
> int* p;
> int *p;
> ```
> The first version emphasises that the *type* of variable `p` is 'pointer to `int`'. The second version emphasises that `p` is a pointer, and dereferences to an `int`. You will find both in common use, and both versions are treated identically by the compiler. 
>
> There is however one important aspect to bear in mind when declaring multiple variables in the same statement. To illustrate:
> ```cpp
> int* p1, p2;   // <- declares p1 as a pointer, but p2 as a regular 'int'!
> int *p1, *p2;  // <- p1 & p2 are both pointers to 'int' 
> ```
> In this case, the placement of the space and the asterisk definitely does matter! For this reason, many style guides require pointers to be declared on separate lines (e.g. [Google's C++ style guide](https://google.github.io/styleguide/cppguide.html#Pointer_and_Reference_Expressions)):
> ```cpp
> int* p1;
> int* p2;
> ```


> [!IMPORTANT] 
> Just declaring a pointer variable does not mean that it points to a valid value in memory - you must first initialise it to point to an existing, valid memory location!

```cpp
int* p1;    // <- uninitialised: could point to any memory location, valid or not!
int val = 1000;
p1 = &val;  // <- p1 is now set to the address of the variable val
```

In this context, the `&` symbol is the [address-of operator](https://www.geeksforgeeks.org/cpp/cpp-pointer-operators/). This returns the memory address of its operand. Therefore, the `p1` variable now points to (contains the address of) the memory location of the variable we have named `val`, which holds an `int` set to the value 1000. It is sometimes useful to visualise this relationship using a pointer diagram:

![Pointer diagram](assets/pointer.png)

To access the value stored at the memory address provided by a pointer, we can use the [deference operator](https://www.geeksforgeeks.org/cpp/cpp-pointer-operators/), `*`. To illustrate:
```cpp
int x = 10;       // <- x is now the name of a memory location containing an 'int' with value 10
int* p = &x;      // <- p is now a pointer to an 'int', set to the address of x
std::cout << *p;  // <- dereferencing p provides the value stored at memory address p: prints 10
std::cout<< p;    // <- the raw value of p is the address of x: prints e.g., 0x7ffeee6ea53c
```

- `p` → *where* is the data (an offset into the memory array)
- `*p` → *what* is the data (require knowing the *type* of the data stored at address `p`)


> [!NOTE]
> Different operators have different meanings in different contexts, which can quickly become very confusing! Hopefully with a bit of practice, you will quickly become familiar with this. In the meantime, as a quick summary:
> 
> **The ampersand `&`**:
> - when used in declarations, declares a reference to the specified type:
>   ```cpp
>   int x = 10;
>   int& v = x;  // <- v is a reference to the variable x (an alias for the variable x)
>   ```
> - when used as a prefix for another variable, returns the address of that variable:
>   ```cpp
>   int x = 10;
>   std::cout << &x;  // <- prints out the memory address of x (not the value 10!)
>   ```
> - when used as a binary operator between two variables, this is the [bitwise AND operator](https://www.geeksforgeeks.org/cpp/cpp-bitwise-operators/) (which you should not need to know about on this course):
>   ```cpp
>   int x = 10, y = 20;
>   std::cout << x&y;  // <- prints out the result of the bitwise AND operation between x & y
>   ```
> - when doubled up and used as a binary operator between two variables, this is the [logical AND operator](https://www.geeksforgeeks.org/dsa/logical-and-operator-in-programming/):
>   ```cpp
>   int x = 10, y = 20;
>   std::cout << ( x == 10 ) && ( y == 20 );  // <- prints out true/false depending on tests performed
>   ```
> **The asterisk `*`**:
> - when used in declarations, declares a pointer to the specified type:
>   ```cpp
>   int x = 10;
>   int* p = &x;  // <- p is a pointer to 'int', initialised to the address of x
>   ```
> - when used as a prefix for another variable (assumed to be a pointer!), returns the value of the variable at that memory location:
>   ```cpp
>   int x = 10;
>   int* p = &x;
>   std::cout << *p;  // <- prints out the value stored at memory address p
>   ```
> - when used as a binary operator between two variables, this is the multiplication operator:
>   ```cpp
>   int x = 10, y = 20;
>   std::cout << x*y;  // <- prints out the result of x×y = 200;
>   ```
> The above will hopefully clear up most of the confusion... If in doubt, it can be useful to use brackets to avoid any ambiguity. For example:
> ```cpp
> int x = 10, y = 20;
> int* p = &y;
> std::cout << x * (*p);   // <- prints out the result of multiplying x by the value stored at p
> ```

## Exercises



<br>
 
> ▶️ Write a C++ program that:
> 1. declares an integer variable `x` and assigns it a value.
> 2. declares a pointer `p` that stores the address of `x`.
> 3. prints the value of `x`, the address stored in `p`, and the value obtained by dereferencing `p`
> 
> *[🔍 check your answer](../blob/2B_answers/examples/2B/pointers/main.cpp)*

<br>

## From pointers to arrays

Now that we understand what pointers are, we can introduce the relationship between arrays and pointers. Up to now, we have treated arrays as collections of elements stored in contiguous memory. But there is a subtle detail in how C & C++ treat arrays: the variable that we use to represent an array is actually implemented as a *pointer*, holding the memory address of the first element of the array. Each of the remaining elements is understand to be located at the next contiguous memory locations after the preceding element.

To illustrate, if we declare an array of `int` as:
```cpp
int values[4] = {1, 2, 3, 4};
```
The variable `values` represent our array, but is implemented as a *pointer* holding the address of the first element: `values` is equal to `&values[0]`.

The following two lines will therefore print the same memory address:
```cpp
std::cout << values << "\n";
std::cout << &values[0] << "\n";
```

Let's create the following 1D and 2D arrays:

```cpp
int p1[3] = {1000, 500, 750};
int p2[2][3] = { {1000, 500, 750}, {100, 200, 300} };
```

The array variable `p1` (which is in fact a *pointer* to an `int`) holds the memory address of the first element, the second and third elements are contained at memory locations immediately following this, as shown in (a) in the figure below. The same concept is applied for 2-D arrays pointers (see (b) in the figure below). This is the reason why the compiler needs to know the sizes of higher-dimensional arrays at compile-time: from looking at Figure 2b alone we wouldn’t know if `p2` was a 2×3 array or a 3×2 array (or indeed a 1-D array of 6 elements). Therefore, this information needs to be specified in the array declaration, and will be remembered by the compiler so that it can access the array elements correctly.

![Pointer diagram](assets/array_pointers.png)

### Pointer arithmetic

The fact that C-style arrays are implemented using pointers provides us with another way to access array elements: using [pointer arithmetic](https://www.geeksforgeeks.org/c/pointer-arithmetics-in-c-with-examples/). Since pointers are essentially integer values (an *offset* or *index* into the vast 1D array of memory), we can perform numerical operations on them. However, when operating on *pointers*, a special set of rules apply: we can only add to or subtract from a pointer, or compare two pointers. Furthermore, when adding to a pointer, the size of the data type being pointed to will be taken into account. 

For example, if we have a C-style array of `int`, we can take a pointer to it:
```cpp
int array [5];
int* p = array;
```
We can then *increment* the pointer:
```cpp
p++;
```
If we print out the memory address before and after incrementing, we would see that the value of `p` has increased by 4. This is because an `int` is (typically) a 32-bit variable, which takes up 4 bytes in memory. Since the compiler knows that `p` is a pointer to `int`, and the size of an `int` is known, it is understood that incrementing the pointer by 1 means 'move the pointer along to the next `int`': in other words, shift the address by 4 bytes.

If we had instead used an array of `short int` and taken a pointer to it, incrementing that pointer would only increase the value in the pointer by 2 (since a `short int` is (typically) a 16-bit, 2-byte variable):
```cpp
short int array [5];
short int* p = array;
p++;    // p now points a memory location 2 bytes along from array
```
Similarly, if using an array of type `double`, incrementing the pointer would increase its value by 8 bytes (`double` is typically a 64-bit, 8-byte variable). 

Since the array variable is itself implemented as a pointer, this means that we can write:
```cpp
int p1[3] = {1000, 500, 750};
std::cout << *p1 << "\n";       //prints 1000: equivalent to p1[0]
std::cout << *(p1+1) << "\n";   //prints 500: equivalent to p1[1]
std::cout << *(p1+2) << "\n";   // prints 750 : equivalent to p1[2]
```
As you can see, `*(arrayName+i)` is equivalent to `arrayName[i]` &ndash; though in most cases, the subscript notation is far more expressive!

Adding some integer *n* to a pointer allows us to access the *n*th element of the underlying array (assuming the pointer did refer to an array!), regardless of the size of each element. This only works because the type of the pointer specifies not only that it is a pointer (a memory location), but also what *type* (and therefore what *size*) of data are stored at that location. 

> [!WARNING]
> Pointer arithmetic is a very powerful tool, but also very difficult to handle! In modern C++, its use is considered unsafe and best avoided. There are typically cleaner and safer ways to achieve the same effect.


## Passing arrays to functions: 

Arrays can be passed as arguments to functions, just like any other variable. However, all array arguments to functions are treated as pass-by-reference. The reason for this is that arrays are in fact pointers.

> [!NOTE] 
> When you pass an array to a function, you are not passing the entire array, only the memory address of (pointer to) its first element.

The syntax for passing array arguments to functions is:

```cpp
void func (int x[]);
```
or:
```cpp
void func (int x[][3]);
```

> [!NOTE] 
> For 1-D arrays we don’t need to specify the array size in the function declaration, but for 2-D arrays we do need to specify at least the second array dimension. 

As an example: 
```cpp
#include <iostream>

void printArray (int arr[], int size) 
{
    for (int i = 0; i < size; ++i) {
        std::cout << arr[i] << " ";
    }
    std::cout << "\n";
}

int main() 
{
    int values[5] = {1, 2, 3, 4, 5};
    printArray(values, 5);   // only the address of values[0] is passed
}
```
Because [the array decays into a pointer](https://www.geeksforgeeks.org/cpp/array-decay-in-c/) when passed to a function, the function can only know where the array starts, but not its *size*, or where it ends. Therefore, when passing a C-style array to a function, we should also pass the *size* of the array:
```cpp
void printArray (int arr[], int arraySize) 
{
    ...     
}
```

### Modifying the array in a function

Because the function receives a pointer to the array’s first element, any change to `arr[i]` inside the function modifies the original array. For example:
```cpp
void increment (int arr[], int size) 
{
    for (int i = 0; i < size; ++i) {
        arr[i]++;
    }
}

int main() {
    int nums[3] = {10, 20, 30};
    increment (nums, 3);

    // nums is now {11, 21, 31}
}
```

<br>

> ▶️ Write a C++ function that computes the average of a 5x4 matrix of type `double`. 
>
> Write a `main()` function declaring a 5x4 C-style array, initialise each element so that its value is the product of its (i,j) indices (i.e. M(i,j) = i×j), and use your function to compute and print out the average of the matrix.
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/passing_array_to_function/main.cpp)*

<br>


## C-style strings

So far, we have been dealing mostly with numeric data types. However, programs also need to interact with text. At heart, text can be represented as an array of *characters*, and this is indeed how all programming languages handle textual data. In programming, the data structure that holds a piece of text is called a [string](https://en.wikipedia.org/wiki/String_%28computer_science%29).

In C, a string is stored using a C-style array holding elements of type of `char`; a `char` is an 8-bit, 1-byte integer. Each number in the array corresponds to a distinct letter or character, according to the specific [character encoding](https://en.wikipedia.org/wiki/Character_encoding) used by the operating system. To keep things simple, you can typically assume that text is encoded using [ASCII](https://en.wikipedia.org/wiki/ASCII) &ndash; though things can get much more complicated when catering for multiple nationalities given the additional characters not included in the basic ASCII set (e.g. characters with accents, or from different alphabets). 

For example, the letter `A` is encoded in ASCII as the number 65, while the lowercase equivalent is the number 97. Perhaps counterintuitively, the character for the number `0` is encoded as 48. Punctuation and other non-printing characters also feature in the encoding: `.` is 46, space (` `) is 32, and newline (`\n`) is 12 (refer to [the complete ASCII encoding](https://www.ascii-code.com/) for details). 

The examples below show different ways to specify how the string "Hello" would be encoded as a C-style string, all producing the same result:
```
char str[] = { 72, 101, 108, 108, 111, 0 };      // <- null-terminated - see below
char str[] = { 'H', 'e', 'l', 'l', 'o', '\0' };  // <- single characters can be provided within single quotes
char* str = "Hello";     // <- using a pointer to 'char', which is equivalent
```

> [!NOTE]
> Note the use of single quotes (`'`) to specify a single character (of type `char`). This is called a [character literal](https://www.geeksforgeeks.org/cpp/multi-character-literal-in-c-cpp/): the compiler will substitute the letter provided with its ASCII encoding. Hence, writing `'H'` is equivalent to writing the number 72 (its ASCII code). You can only use single quotes to provide a single character.
> 
> In contrast, double quote (`"`) are used to specify a [string literal](https://www.geeksforgeeks.org/c/strings-in-c/) (see below): a full string or sequence of characters. These are fundamentally different types: one is a single `char`, while the other is an *array* of `char`. 

Since strings consist of arrays of characters, they are represented in C as C-style arrays of `char` &ndash; though with a few key differences. As before, a C-style array is effectively a pointer, and this is also true for C-style strings. But since strings are used so widely, there must be a mechanism to determine their size. The original developers of the C language decided to handle this by using the ASCII code 0 (the null character) as the end of string delimiter: a string is a therefore a null-terminated array of `char`. 

> [!NOTE]
> The decision to use a null-terminated array to represent strings has caused all types of issues and security problems &ndash; prompting some to refer to this decision as [the most expensive one-byte mistake](https://cacm.acm.org/practice/the-most-expensive-one-byte-mistake/). Nonetheless, this is how C represents strings, and since C++ is a superset of C, you need to know about this!

Since strings are arrays of `char`, you will often encounter code that makes extensive use of pointers to `char`. Indeed, when writing a [string literal](https://www.geeksforgeeks.org/c/strings-in-c/), its type is understood by the compiler to be `char*`:
```cpp
char str[] = "some text";    // <- here, "some text" is a string literal
const char* p = "safer using const";  // <- since you can't modify a string literal, it's safer to declare it const!
```

Given its somewhat unusual representation, the C language provides a number of functions to handle strings (some of which are [considered unsafe](https://www.geeksforgeeks.org/c/why-strcpy-and-strncpy-are-not-safe-to-use/) and have been the cause of many bugs and expensive security hacks). Thankfully, C++ provides a different way to handle strings: the `std::string` class (see below). We will therefore not cover C-style strings in any more depth, other than to alert you to their existence in case you come across them elsewhere. 


## Limitations of C-Style arrays

### Fixed size limitation

Once a C-style array is declared, its size cannot be changed.
- The size must be known at compile time
- You cannot add or remove elements
- You cannot resize the array during execution

### Lack of bounds checking

C-style arrays do not perform any bound checks.
```cpp
int myArray[10];
myArray[100] = 5;   // ❌ compiles, but is WRONG
```  
Accessing `myArray[100]` is allowed by the compiler but the program accesses memory that does not belong to the array. This leads to [undefined behavior](https://en.wikipedia.org/wiki/Undefined_behavior)/crashes (a major security vulnerability) at runtime.

> [!IMPORTANT]
> This is one of the most dangerous aspects of C-style arrays.

## Modern C++ Alternatives

- **`std::vector`:** this is the standard dynamic and resizable container in modern C++ for general use.
- **`std::array`:** this is the modern, safer alternative for fixed-size arrays.
- **`std::string`:** this is the C++ way to handle strings.

These data structures are part of the Standard Template Library (STL).




# STL Containers

So far, we have worked mainly with basic data types (`int`, `float`, `char`, etc.) and C-style arrays. While these are fundamental, modern C++ provides a rich set of higher-level data structures designed to make programs safer, clearer, and easier to maintain.

These data structures are available through the [Standard Template Library](https://www.geeksforgeeks.org/cpp/the-c-standard-template-library-stl/) (STL), which includes a set of containers that are extremely useful and very widely used. These include:

- `std::vector<...>`: a *template class* used to hold a dymically-sized container of any other type.
- `std::array<...>`: a *template class* used to hold a fixed-sized container of any other type.
- `std::string`: a *class* to hold dymically-sized container of characters, used to represent *text*.

> [!NOTE]
> We will cover *classes* and *templates* in more detail later in the course. For now, we will simply look at how to use them.


## The `std::vector` class

The `std::vector` class is used to store a *dymically-sized* array of items of some data type. Here, *dynamically-sized* means the size of the vector can be modified while the program is running (in contrast to *fixed-sized arrays*, whose size is set at compile time, and cannot be changed later while the program is running). 

The `std::vector` class is part of the [C++ Standard Template Library](https://www.geeksforgeeks.org/the-c-standard-template-library-stl/) (STL), and is an example of a [template class](https://www.geeksforgeeks.org/cpp/templates-cpp/): it is a *generic* container, which can be used to contain other data types. 

To use it, we need to *include* the `<vector>` header file:
```cpp
#include <vector>
```
The other main difference is the way the class is *declared*. In particular, we need to specify the *type* of the elements to be stored in the vector within angled brackets (`<>`). For example:
```cpp
std::vector<int> ivec;          // <- declare an empty vector of elements of type 'int'
std::vector<float> fvec;        // <- declare an empty vector of elements of type 'float'
std::vector<std::string> svec;  // <- declare an empty vector of elements of type 'std::string'
```
The *contained* data type is part of the type of a `std::vector`:
- `std::vector` itself is not a type &ndash; you cannot create a variable of type `std::vector`.
- `std::vector<float>` is a proper data type.

We can also state the initial size of the vector when declaring it:
```cpp
// declare a vector containing 10 elements of type 'std::string':
std::vector<std::string> svec (10);
```
If necessary, we can also specify the initial value for all the elements:
```cpp
// declare a vector containing 8 elements of type 'double', each initialised to 0:
std::vector<double> dvec (8, 0.0);  
```
We can also initialise a `std::vector` using an initialiser list:
```cpp
// declare a vector containing 3 elements of type 'float' initialised to the respective values shown:
std::vector<float> data = { 1.34, 3.32, -0.23 };
```



We can query the size of the vector (the number of elements) using the `size()` method:
```cpp
int n = vec.size();
```

> [!NOTE]
> **The dot operator**
> 
> In the previous example, you will have noticed the use of syntax of this form:
> ```cpp
> vec.size();
> ```
> 
> We are using the [*dot operator*](https://www.geeksforgeeks.org/dot-operator-in-cpp/), which provides direct access to members of an *object*. It takes this general form:
> ```cpp
> variable.member
> ```
> where `variable` is an *instance* of an object (a *class* or *struct* &ndash; we'll cover these later), and `member` is a variable or function that is a *member* of that object
> 
> We will cover this in detail in future sessions. For now, it is sufficient to think of the dot operator as a kind of possessive: `variable`'s `member` (or the `member` of `variable`). For example, `mesg.size()` is equivalent to: `mesg`'s `size()`

We can check whether the vector is empty (i.e. contains zero elements):
```cpp
if (vec.empty()) ...
```
As with C-style arrays, we can access any element using the [subscript operator](https://learn.microsoft.com/en-us/cpp/cpp/subscript-operator): 
```cpp
float val = vec[3]; // <- assigns the value of the element at index 3 (fourth element) to the variable 'val'
vec[2] = 5;         // <- assigns the value 5 to the element at index 2 (third element)
```

We can remove all elements from the vector. After this call, `vec.size()` is 0:
```cpp
vec.clear();
```

> [!NOTE] 
> Access via `vec[i]` does not (by default) perform bounds checking. Safer access can be achieved using `vec.at(i)`, which throws an exception if `i` is out of range.

We can loop over all elements (e.g. to print each element):
```cpp
for (int i = 0; i < vec.size(); i++)
  std::cout << vec[i] << ' ';
std::cout << "\n";
```

> [!NOTE] 
> When you declare a vector *without* specifying its size, for example: 
> ```cpp
> std::vector<int> vec;
> ```
> This declaration creates an empty vector:
> - no elements are stored
> - no memory is allocated for the elements
> - `vec.size()` returns 0
> - `vec.empty()` returns true
> 
> **Attempting to access elements at this point (e.g. vec[0]) results in [undefined behaviour](https://en.wikipedia.org/wiki/Undefined_behavior).**


To add new elements to a vector, we can use [the `push_back()` method](https://www.geeksforgeeks.org/cpp/vector-push-back-cpp-stl/) which *appends* the given value to the end of the vector, making the vector *grow* in size by one element as a consequence: 
```cpp
std::vector<int> vec;

vec.push_back (1);
vec.push_back (6);
vec.push_back (10);

// vec now has size 3:
std::cout << "vec now has size " << vec.size() << "\n";
```

In addition to adding elements with `push_back()`, `std::vector` provides methods to remove elements: [the `pop_back()` method](https://www.geeksforgeeks.org/cpp/vector-pop-back-in-cpp-stl/) removes the last element, shrinking the vector by one.
```cpp
std::vector<int> v = {1, 2, 3};
v.pop_back();   // removes the value 3
```

> [!IMPORTANT]
> Calling pop_back() on an empty vector results in [undefined behaviour](https://en.wikipedia.org/wiki/Undefined_behavior).
>
> Always check whether the vector is empty using the [`empty()` method](https://www.geeksforgeeks.org/cpp/vector-empty-in-cpp-stl/) before accessing or removing elements.

The [`resize()` method](https://www.geeksforgeeks.org/cpp/vector-resize-c-stl/) can be used to grow or shrink the vector to the desired size, optionally setting any newly-added elements to the value specified:
```cpp
std::vector<int> vec = { 3, 6, 9, 12, 15 };

vec.resize (3);
// vec now contains { 3, 6, 9 }

vec.resize (6, 4);
// vec now contains { 3, 6, 9, 4, 4, 4 }
```

<br>

> ▶️ Write a `main()` function that declares a `std::vector` of `int`, prompts the user to enter a series of integers on the terminal (with the value zero to stop), reads in these values using `std::cin`, and *appends* them to your vector using the `push_back()` method until the value 0 is encountered. Your program should then report the number of elements in the vector, their sum, and their product. 
> 
> *[🔍 check your answer](../blob/2B_answers/examples/2B/vector/main.cpp)*

<br>


### Passing a `std::vector` to a function

A `std::vector` is a C++ object. When passing it to a function, it can be passed:
- **by value** → makes a full copy (expensive) (e.g., `void print (vector<int> vec);`)
- **by reference** → no copy, allows modification (e.g., `void print (vector<int>& vec);`)
- **by `const` reference** → no copy, read-only access (e.g., `void print (const vector<int>& vec);`) &ndash; recommended when not modifying.

**Best practice** → pass vectors by `const` reference unless the function needs to modify them.

<br>

> ▶️ Write a function that returns the mean value of a `std::vector<int>`, and a `main()` function that declares a vector of four integers initialised to {1, 2, 3, 4}, computes the mean, and prints the result.
> 
> *[🔍 check your answer](../blob/2B_answers/examples/2B/passing_vector_to_function/main.cpp)*

<br>

Look online for further details about the `std::vector` class ([cppreference](https://en.cppreference.com/w/cpp/container/vector), [cplusplus](https://cplusplus.com/reference/vector/vector/), [GeeksForGeeks](https://www.geeksforgeeks.org/vector-in-cpp-stl/), ...)



## The `std::array` class 

The `std::array` class is part of the C++ Standard Template Library (STL)  and is used to store a *fixed-size* array of items of the some data type. Like `std::vector`, it is a *template* class, but, unlike `std::vector`, the size of a `std::array` must be known at compile time and cannot be changed while the program is running.

In this sense, `std::array` plays a role similar to C-style arrays, but with important advantages: it is a proper C++ object and provides a safer and more modern interface.

To use it, we need to include the <array> header file:

```cpp
#include <array>
```
When declaring a `std::array`, we must specify two *template parameters*: the *type* of the elements, and the *number* of elements (the size). For example:
```cpp
std::array<int,5> iArr;     // <- declares an array of 5 'int' (uninitialised)
std::array<float,10> fArr;  // <- declares an array of 10 'float' (uninitialised)
```
As for the `std::vector` class, we can initialise the `std::array` contents using an initialiser list:
```cpp
std::array<int,4> myArr = {1, 2, 3, 4}; 
```

Key differences from `std::vector` include:
- the size is fixed at compile time,
- the size cannot be changed,
- no `push_back()`, `pop_back()`, or `resize()` methods can be used.

However, `std::array` still knows its own size through `myArray.size()`, and supports bounds-checked access using the `myArr.at(i)` method to access the elements.

> [!NOTE]
> `arr.empty(`) always returns false: unlike `std::vector`, a std::array is never empty (unless its size is 0, which is rarely useful!).

Like `std::vector`, `std::array` is a C++ object and can be passed to a function by value, by reference, or by const reference.

<br>

> ▶️ Write a function that computes and returns the [root mean square value](https://en.wikipedia.org/wiki/Root_mean_square) of a `std::array<int,5>`. In `main()`, declare a `std::array<int,5>` initialised to {1, 2, 3, 4, 5}, call the function, and print the result.
> 
> *[🔍 check your answer](../blob/2B_answers/examples/2B/array/main.cpp)*

<br>


## The range-based `for` loop

The range-based `for` loop (introduced previously) is perfectly suited to iterating over STL containers (such as a `std::vector` or `std::array`). To recap, this is what it looks like: 
```cpp
for (auto item : vec)
  statement;
```
- the `for` keyword declares the start of the loop
- `vec` is the *container* (e.g. a `std::vector`) whose elements we wish to iterate over
- `item` is the variable that will contain a *copy* of each element for processing within the loop
- `auto` is a special keyword, requesting that the compiler *deduce* the type of `item` from the context. 
  > 🎓 Technically, what we need to specify here is the *type* of `item`, but the `auto` keyword means we can leave it up to the compiler to work this out, based on the type of element stored in `vec`.
- `statement` is the code to execute for each iteration (for each element in `vec`)

In the example below, we iterate over the contents of `vec`, and print out each element on its own line:
```cpp
#include <iostream>
#include <vector>

int main ()
{
  std::vector<int> vec = { 8, -2, 31 };

  for (auto x : vec)
    std::cout << x << "\n";

  return 0;
}
```

This little program will produce the output:
```
8
-2
31
```

This form of looping is not only cleaner, it is also more *expressive* (it's more obvious that we are iterating over the container) and *safer* (less chance of us making mistakes with the bounds checks, etc). The recommendation is to always use a range-based `for` loop where appropriate, and only use a standard `for` loop in the (rare) cases where a range-based `for` loop can't be used (for example, if you need access to the *index* of each element within the loop).

<br>

> ▶️ Write the following functions:
> - A function that prompts the user to enter the size of the vector and each element, then stores the values in a vector, and returns it.
> - A function that takes a vector of integers as input and returns the product of its elements.
> - A function that takes a vector of integers as input and returns the index of the minimum element in the vector.
>
> Write a `main()` function that creates the vector using the input function, calls the other two functions above, and prints the product of the elements and the index of the minimum value.
>
> **Use the appropriate form of the `for` loop depending on the task.**
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/looping_over_vector/main.cpp)*

<br>


## The `std::string` class

So far, we have worked mainly with numeric data types and containers. When dealing with textual data, however, C++ provides a dedicated and much safer container: `std::string`.

A `std::string` is effectively a specialisation of the `std::vector` that contains elements of type `char`, with added functionality specifically to handle text. As such, many features of the `std::vector` class also apply to `std::string`. It represents a sequence of characters whose size can change dynamically while the program is running. Unlike C-style strings (`char*`), `std::string` automatically manages memory and keeps track of its own length, making it far easier and safer to use.

To use this class, we need to *include* the `<string>` *header*:
```cpp
#include <string>
```
We can then declare a string called `mesg`:
```cpp
std::string mesg;
```
or declare a string called `mesg`, initialised with the content "some text":
```cpp
std::string mesg = "some text";
// or equivalently:
std::string mesg ("some text");
```

In the above, note that `"some text"` is provided as a C-style [string literal](https://www.geeksforgeeks.org/c/strings-in-c/) (see [C-style strings](#c-style-strings) above).


<br>

> ▶️ Write a program that declare a string called `name`. Initialise it to your own name, then use it to print out the greeting `Hello NAME!` (substituting NAME with your own name). 
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/string_init/main.cpp)*

<br>

We can retrieve the length of the string (as an integer), or check whether it is empty (zero-length):
```cpp
mesg.size();
// or equivalently:
mesg.length();
// check if empty:
if (mesg.empty()) ...
```

<br>

> ▶️ Write a program that declare a string called `name`. Set its value by reading from the terminal (with a suitable prompt!), then use a single `std::cout` line to print out a message of the form:
> ```
> The word "INPUT" contains 5 characters.
> ```
> where `INPUT` was the string entered by the user.
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/string_length/main.cpp)*

<br>

> [!TIP]
> You may be wondering how to print out inverted commas `"`, given that this is the symbol used to delimit the string. This is another case where the escape `\` symbol comes in handy: you can use the *escape sequence* `\"` to print out inverted commas *without* terminating the string. 


<br>

As with `std::vector`, we can access a single character at index `n`:
```cpp
std::cout << mesg[n] << "\n";
mesg[n] = 'a';
```

> [!IMPORTANT]
> As mentioned previously, Note the use of *single* inverted commas (`'`) to enclose single characters, and *double* inverted commas (`"`) for full strings.  This is important: single characters are of type `char`, while full strings are *arrays* of `char`: they are fundamentally different types.

We can assign a different set of text to the string, discarding previous contents:
```cpp
mesg = "Hello";
```

We can append text to a string:
```cpp
mesg += " World!"    // mesg now contain "Hello World!"
```
or concatenate two strings together (this returns a new `std::string`):
```cpp
std::string longer_str = mesg + " How are you?";

// typical use case:
std::cout << mesg + " How are you?\n";
```
We can clear the string (empty it):
```cpp
mesg.clear();
```


To check whether two strings are identical:
```cpp
if (mesg == "some string") ...
// or assuming there is another std::string called 'other':
if (mesg == other) ...
```

We can also check whether the string starts with (or ends with) a certain prefix or suffix:
```cpp
if (mesg.starts_with ("prefix")) ...
if (mesg.ends_with ("suffix")) ...
```

> [!WARNING]
> The `starts_with()` and `ends_with()` methods were introduced in the C++20 version of the standard. To use these, you will need to instruct the compiler to assume that version. This can be done by adding the `-std=c++20` option to the `g++` command, for example:
> ```
> $ g++ -std=c++20 main.cpp -o main
> ```

To find the index of the first occurrence of a given sub-string:
```cpp
auto n = mesg.find ("World");
// note: this returns the special value 'std::string::npos' if no match found
```

We can extract a substring from an existing `std::string` using [the `substr()` method](https://www.geeksforgeeks.org/cpp/substring-in-cpp/):
```cpp
std::string filename = "myfile.txt";
std::cout << "substring of size 3 starting from 7th character is: \"" << filename.substr (7,3) << "\"\n";
```

<br>

> ▶️ Write a program to prompt the user for a filename, then read the filename from standard input into a `std::string`. Check whether the file ends with a `.txt` extension, and print out the filename with the `.txt` suffix removed (i.e. without the last 4 characters). 
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/string_manipulation/main.cpp)*

<br>


The `std::string` class offers a lot more functionality than presented here.  However, the information above should already provide you with the necessary tools to tackle most tasks. For full details, have a look online ([cppreference](https://en.cppreference.com/w/cpp/string/basic_string), [cplusplus](https://cplusplus.com/reference/string/string/), [GeeksForGeeks](https://www.geeksforgeeks.org/strings-in-cpp/), ...)


### String formatting

We often want to print formatted text to terminal, for example:
```cpp
std::cout << "The user \"" << username << "\" is not logged in\n";
```
But sometimes, we only want to generate the string holding this entire message, *without* printing it to terminal. In this case, we can use the [concatenation operator](geeksforgeeks.org/cpp/string-concatenation-in-cpp/):
```cpp
std::string message = "The user \"" + username + "\" is not logged in";
```
which we could (if necessary) then print on the terminal:
```cpp
std::cout << message << "\n";
```

But what if we want to print information that isn't already a string, for example:
```cpp
std::cout << "The file \"" << filename << "\" contains a " 
    << nrows << "x" << ncolumns << "table of data\n";
```
where `nrows` and `ncolumns` are integers?

We can still to this using the string concatenation operator, but we first need to convert the numeric information to its string representation, which can be done using [the `std::to_string()` function](https://www.geeksforgeeks.org/cpp/stdto_string-in-cpp/):
```cpp
std::string message = "The file \"" + filename + "\" contains a " 
    + std::to_string(nrows) + "x" + std::to_string(ncolumns) + "table of data\n";
```

#### Better string formatting: `std::format()`

While this will be sufficient for our needs in many cases, C++20 introduced a more expressive alternative, which you are encouraged to use in your own code when required: [the std::format() function](https://www.geeksforgeeks.org/cpp/cpp-20-std-format/). 

To use it, we first need to *include* the `<format>` header:
```cpp
#include <format>
```

This is what the example above would look like using `std::format()`:
```cpp
auto message = std::format ("The file \"{}\" contains a {}x{} table of data\n",
    filename, nrows, ncolumns);
```
As you can see, the first argument consists of the *format string*, which can include placeholders in braces (`{}`), followed by the values that we wish to insert into each placeholder in order.

> [!WARNING]
> The `std::format()` function was introduced in the C++20 version of the standard (as is the case for the `starts_with()` and `ends_with()` methods mentioned above). To use it, you will need to instruct the compiler to assume that version. This can be done by adding the `-std=c++20` option to the `g++` command, for example:
> ```
> $ g++ -std=c++20 main.cpp -o main
> ```


If required, we can provide additional options to customise the formatting more precisely within each placeholder. For example:
```cpp
double elapsed_time;
double result;
...
auto report = std::format (
    "The algorithm completed within {:.3f}s, with final result = {:.5f}",
    elapsed_time, result);
```
which ensures the time is shown with 3 digits of precision, while the final result is shown with 5 digits of precision. 

There are many more options to control formatting using `std::format`. Please refer to [the online documentation](https://en.cppreference.com/w/cpp/utility/format/spec.html) for details. 

<br>

> ▶️ Write a program to declare the following variables:
> ```cpp
> std::string name = "joe";
> int age = 26;
> float weight = 68.3;
> double result = 0.02342;
> ```
> Then print the information formatted so that it looks like this:
> ```cpp
> Patient "joe" (age 26, weight 68.3kg): result = 0.02342
> ```
> Do this using:
> - `std::cout` directly
> - by forming a `std::string`, using the concatenation operator and `std::to_string()`
> - by forming a `std::string`, using the `std::format()` function
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/string_formatting/main.cpp)*

<br>



# Introducing STL algorithms

## The philosophy of the STL

A central design principle of the C++ Standard Template Library (STL) is **separation of concerns**. Rather than combining data storage and operations into a single component, the STL clearly separates responsibilities into three distinct parts:
- Containers → to store the data
- Algorithms → to operate on the data
- Iterators → to connect containers and algorithms 

### Containers: store Data

Containers are responsible only for storing and managing data. They decide:
- how elements are stored in memory,
- how memory is allocated and deallocated,
- how elements are accessed.

Examples include: [`std::vector`](https://en.cppreference.com/w/cpp/container/vector.html), [`std::array`](https://en.cppreference.com/w/cpp/container/array.html), [`std::list`](https://en.cppreference.com/w/cpp/container/list.html), [`std::string`](https://www.geeksforgeeks.org/cpp/stdstring-class-in-c/).

Containers do not implement operations such as sorting, searching, or counting. Their responsibility is purely data storage and access.


### Algorithms: Operate on Data
Algorithms perform operations on sequences of elements, such as:
- searching (e.g. [`std::find()`](https://www.geeksforgeeks.org/cpp/std-find-in-cpp/))
- counting (e.g. [`std::count()`](https://www.geeksforgeeks.org/cpp/std-count-cpp-stl/))
- sorting (e.g. [`std::sort()`](https://www.geeksforgeeks.org/cpp/sort-c-stl/))

Crucially, algorithms:
- do not know which container they are operating on,
- do not manage memory,
- operate only on ranges of elements.

This makes algorithms reusable and independent of the underlying data structure.

### Iterators: connect containers and algorithms

Iterators act as the bridge between containers and algorithms. They:
- provide a uniform way to access elements,
- are 'smart pointers' that allow algorithms to traverse container elements,
- hide the container’s internal memory layout.

As an example, the following instruction sorts the elements of the container `v` from beginning to end, provided the container supports random-access iterators.
```cpp
std::sort (v.begin(), v.end());
```

STL containers all provide methods to obtain iterators to the beggining and end of their range: `begin()` and `end()`, which can be used to specify the *range* over which the algorithm is to be applied. These methods return a suitable iterator for that container, pointing to the first element (`begin()`) and *one position beyond the last element* (`end()`). STL containers also provide non-modifying versions, `cbegin()` and `cend()`, which can be used when the container is `const` or not to be modified for any reason.

Iterators are designed to be used like *pointers*. To illustrate, we can create a `std::vector` of `float` and obtain an *iterator* to its first element:
```cpp
std::vector<float> v = { 0.1, 0.2, 0.3, 0.4 };
auto it = v.begin();  // <- 'it' is an iterator currently pointing to the first element in `v`
```
We can [dereference](https://www.geeksforgeeks.org/cpp/cpp-dereferencing/) to iterator to obtain the value of the corresponding element:
```cpp
// We can use the dereference operator to get the value pointed to by the iterator 'it':
std::cout << "Value of first element is: " << *it << "\n";  // <- prints 0.1
``` 

We can increment the iterator to move it along to the next element:
```cpp
it++;    // <- increment iterator: now points to next element in container
std::cout << "Value of the next element is: " << *it << "\n";  // <- now prints 0.2
```

We can also add an integer to the iterator to move along by that many elements:
```
it += 2;    // <- iterator now points two elements further along
std::cout << "Value of the that element is: " << *it << "\n";  // <- now prints 0.4
```
> [!IMPORTANT]
> Note that the iterator to the end of the range `end()` will not point to a valid element: it points one element *beyond* the last one. Any attempt to dereference it will lead to [undefined behaviour](https://www.geeksforgeeks.org/cpp/undefined-behavior-c-cpp/)!
>
> This also means that when specifying a range over which an STL algorithm is to operate, the elements that will be considered range from the start (typically `v.begin()`) up to *but not including* the end (typically `v.end()`). This mirrors the ranges used for standard containers: an array of size 10 contains valid elements from index 0 up to index 9 &ndash; *not* 10.


> [!NOTE]
> What is the *type* of an iterator? This depends on the container and the data type it contains, and whether we are using e.g. `begin()` or `cbegin()`. For example:
> ```cpp
> std::vector<int> v (10, 0);
> auto it = v.begin();      // <- actual type is 'std::vector<int>::iterator'
> auto c_it = v.cbegin();   // <- actual type is 'std::vector<int>::const_iterator'
> ```
> As you can appreciate, iterators have somewhat obscure types, which is why they are invariably used in conjunction with the `auto` keyword, which makes the code much more readable and less error-prone.




## Efficiency and Reliability of STL Algorithms

STL algorithms are designed to be:
- Highly optimized: implemented by experts and tuned for performance.
- Battle-tested: used and tested across millions of lines of production code.
- Reliable: carefully specified by the C++ standard and extensively validated.
- Clear and expressive: code states what is being done, not how.

The STL favours *generic programming*, enabling a small set of algorithms to work across many data structures. STL algorithms are implemented using templates, which means:
- algorithms are not tied to a specific container type
- the same algorithm can operate on different containers
- the container only needs to provide the required interface

> [!IMPORTANT]
> **Not all algorithms work with all containers!**
>
> Each algorithm specifies the type of iterators it requires (e.g. random-access, bidirectional). Consult the online documentation for the specific algorithm and container you wish to use for details.

Use STL algorithms whenever a suitable one exists. They are safer, clearer, and typically more efficient than writing your own custom implementation.

> [!IMPORTANT]
> To use most STL algorithms, we need to *include* the `<algorithm>` header file.


## Basic non-modifying STL algorithms

Non-modifying algorithms are STL algorithms that do not change the contents of a container or size. They examine elements, compute values, or search for information, but leave the original data unchanged.

These algorithms are typically used to:
- search for elements
- count occurrences
- test conditions
- compute simple properties of a container

Examples (given a container *v*):

### Counting occurrences of a specific value

This counts how many times the value `value` occurs in the range specified (between `v.begin()` and `v.end()`):
```cpp
int num = std::count (v.begin(), v.end(), value);
```

### Locating the first occurrence of a value

This returns an iterator to the first element in the range specified (`v.begin()` to `v.end()`) that matches the values `value` provided:
```cpp
auto match = std::find (v.begin(), v.end(), value);
```
If no element matching `value` is found, the algorithm will return `v.end()`.


### Find the maximum element

This returns an iterator to the maximum value in the range specified (`v.begin()` to `v.end()`):
```cpp
auto it = std::max_element (v.begin(), v.end());
```

We can then obtain the *index* of the element within the container, and get its *value* by dereferencing:
```cpp
int index = it - v.begin();   // <- using iterator (pointer) arithmetic
int index = std::distance (v.begin(), it);    // alternative using std::distance() STL function

auto value = *it;   // <- obtain value by dereferencing. 
```

### Example of STL algorithms in action

```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main()
{
    std::vector<int> v = {1, 2, 3, 2, 4, 2};

    int n = std::count (v.begin(), v.end(), 2); //count the number of 2 in v
    std::cout << "Number of 2s: " << n << "\n";

    auto it = std::find (v.begin(), v.end(), 8); //Searches for the first occurrence of 8.  
    if (it != v.end()) {
        std::cout << "Value found: " << *it << "\n";
    } else {
        std::cout << "Value not found" << "\n";
    }
}
```
<br>

> ▶️ Write a C++ program that declares an empty `std::vector<int>` and repeatedly prompts the user to enter integer values from the terminal. Input should continue until the user enters the character `q`, at which point input terminates.
>
> Once the input phase is complete, the program should count how many times the value 4 appears in the vector and print the result. Use an appropriate STL algorithm to perform this operation.
>
> Next, the program should search for the first occurrence of the value 7 in the vector. If the value is found, print both the value and its index within the vector; if it is not found, print an appropriate message indicating that the value does not occur in the vector.
>
> You should organise your program using functions where appropriate, pass vectors safely to functions, and use STL algorithms as appropriate.
> 
> *[🔍 check your answer](../blob/2B_answers/examples/2B/non-modifying_algorithms/main.cpp)*

<br>

## Basic Modifying Algorithms

Modifying algorithms are STL algorithms that change the contents or the order of elements in a container. Unlike non-modifying algorithms, these operations alter the data stored in the container. They:
- are commonly used to reorder elements (e.g. sorting, reversing), transform values, replace specific values, 
- operate on a range of elements defined by iterators,
- usually return `void` or an iterator,
- require non-const iterators, since elements are changed.

### Removing elements from a container

For some containers, we can remove the last element using `pop_back()`. But what if we need to remove elements from the beginning or middle of the container? In this case, we can use the [`erase()`](https://en.cppreference.com/w/cpp/container/vector/erase.html) method:
```cpp
std::vector<int> v = { 1, 2, 3, 4, 5 };
v.erase (v.begin()+2);   // <- 'v' now contains { 1, 2, 4, 5 }
v.erase (v.begin(), v.begin()+2);   // <- 'v' now contains { 4, 5 }
```

If we wish to remove all occurences of a specific value from the container, we can use the [`std::erase`](https://en.cppreference.com/w/cpp/container/vector/erase2) STL function instead (this was introduced with C++20):
```cpp
std::vector<int> v = { 1, 2, 3, 4, 5, 3, 4, 2, 3, 6 };
int num_erased = std::erase (v, 3);   // <- 'v' now contains { 1, 2, 4, 5, 4, 2, 6 }
std::cout << "Erased " << num_erased << " elements\n";
```
This function returns the number of matching elements that were erased.


### Sorting

To sort the elements of a container, we can use the `std::sort()` STL algorithm, which the values in the range provided (`v.begin()` to `v.end()`) in ascending order:
```cpp
std::sort (v.begin(), v.end());
```

We may sometimes need to sort in a different order, or according to different rules. There are various ways of handling this (though we will not cover them here):
- provide a [predicate function](https://www.geeksforgeeks.org/dsa/binary-search-intuition-and-predicate-functions/) to `std::sort()`, either as a regular function, or as a [lambda expression](https://www.geeksforgeeks.org/cpp/lambda-expression-in-c/);
- [operator overloading]((5A)-operator-overloading) (to define what the operator `<` means).

### Reversing the order of elements 

We can use [`std::reverse`](https://www.geeksforgeeks.org/cpp/stdreverse-in-c/) to reverse the order of elements in a range:
```cpp
std::vector<int> v = {1, 2, 3, 4, 5};
std::reverse (v.begin(), v.end());   // <- 'v' now contains { 5, 4, 3, 2, 1 }
```

### Replacing a value with another

We can use [`std::replace`](https://www.geeksforgeeks.org/cpp/stdreplace-stdreplace_if-c/) to replace all occurrences of one value with another:
```cpp
std::vector<int> v = { 2, 7, 8, 5, 2, 7, 3, 1 }; 
std::replace (v.begin(), v.end(), 2, 1);   // <- 'v' now contains { 1, 7, 8, 5, 1, 7, 3, 1 }
```

> [!NOTE]
> There are many other algorithms available in the STL, and sometimes they can be combined to produce very effective code with minimal effort. To know more, you are encouraged to practice and experiment as much as you can, taking inspiration from online resources such as [Fluent C++](https://www.fluentcpp.com/stl/).


<br>

> ▶️ Write a C++ program to perform the following actions:
> - prompt the user to enter integer values, and read the values into a vector. Your program should stop reading values when the user enters a negative value. 
> - display the contents of the vector on the terminal.
> - sort the vector in ascending order, and display the contents of the vector on the terminal.
> - sort the vector in reverse order, and display the contents of the vector on the terminal.
> - compute the mean of the values in the vector.
> - remove all elements in the vector that are less than the average value, and display the contents of the vector on the terminal.
>
> *Hint: it can be dangerous to iterate over a vector as you remove elements from it (can you see why?). To avoid issues, you may find it safer to remove elements by iterating backwards, starting from the end of the vector rather than the beginning.*
>
> You should organise your program using functions where appropriate, pass vectors safely to functions, and use STL algorithms as appropriate.
>
> *[🔍 check your answer](../blob/2B_answers/examples/2B/using_the_stl/main.cpp)*

<br>
