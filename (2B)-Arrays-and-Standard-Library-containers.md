# C-style arrays

## What is an array? 
An array is a data structure used to store a sequence of values of the same type inside a contiguous block of memory. The values are commonly
referred to as elements. 
In general, the basic syntax to declar an array is `dataType arrayName[arraySize];` 

For example we could define an array of 10 integers as follows: 

```cpp
int myIntArray[10];
```

or an array of 4 floats as

```cpp
float myFloatArray[4];
```

These two instructions create two arrays called _myIntArray_ and _myFloatArray_ capable of storing, resepctively, 10 integers and 4 floats in consecutive memory locations.

Defining an array in C++ does not mean that its elements are initialised, their values will be undefined until we initialise them

## Array Size 
In C++, the array size is specified in square brackets after the variable name.

A key limitation of C-style arrays is that their size must be known at compile time. In other words, **the compiler must know the number of elements in advance.**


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

**C++ does not perform automatic bounds checking.**
Accessing outside the valid index range leads to undefined behaviour and often causes a runtime error.

## Initialization Methods

Arrays can be initialized in several ways:

1. **Initialization at declaration**

    The iniatial values can be listed inside braces {} when the array is declared:

    ```cpp
    int primes[5] = {2, 3, 5, 7, 11};
    ```

    The array has 5 elements, all provided by the initializer list.

2. **Partial initialization**
    ```cpp
    int primes[5] = {2, 3, 5};  // size is 5
    ```
    The values will be assigned sequentially. The first element (index 0) will be 2, second will be 3, and so on. The remaining elements are automatically initialised to zero: This is called .
3.  **Omitting the size during initialization**

    The compiler can infer the size of the array from the initializer list:
    ```cpp
    int primes[] = {2, 3, 5, 7, 11};  // size is 5
    ```
  
## Accessing elements

Once an array has been declared, we can only access and assign to individual elements, not the array as a whole. We can read or modify its elements using the subscript operator **[]**, which takes an integer index.

For example:
```cpp
int myIntArray[10];

myIntArray[0] = 7;  // assign 7 to the first element 
myIntArray[1] = 5;  // assign 5 to the second element
```

```cpp
int number = myIntArray[1];   // assign myIntArray[1] to number
                              // (number becomes 5)
```

## Zero-Based Indexing
C++ arrays use **zero-based indexing**.
This means:

- the first element is at index 0
- the last element is at index arraySize - 1

For example, if I have an array of 5 integers: 
```cpp
int myArray[5]
```
Valid indeces are: 0, 1, 2, 3, 4

Trying to access 
```cpp
myArray[5] //out of bounds
myArray[-1] //invalid value 
```
will generate undefined behaviour


> [!NOTE]
> - Array indices start at 0 (zero-based indexing). 
> - Valid indices for an array of size N go from 0 to N-1. 
> - Accessing an invalid index results in undefined behaviour, which typically causes a runtime error or memory corruption.
> 

To process every element in an array, we typically use a loop. Among all loop types, the for loop is the most common and convenient when working with arrays.

**Classic for loop:** gives explicit control over the index and is necessary when you need to know the position of each element.

```cpp
int scores[5] = {10, 20, 30, 40, 50};

for (int i = 0; i < 5; i++) {
    std::cout << "Element " << i << ": " << scores[i] << std::endl;
}
```
**Range-based for loop (C++11 and later):**  modern C++ encourages using the range-based for loop for readability and safety. This is the preferred style whenever the index is not required.

```cpp
for (int value : scores) {
    std::cout << value << std::endl;
}
```

Advantages:
- No manual index handling.
- No risk of going out of bounds.
- Cleaner and more expressive.

<BR>

> ▶️ Exercise
> Write a C++ program that:
> - Declares an array of 9 integers.
> - Initialises it using a braced initializer list with numbers {1..9}.
> - Uses a for loop to print each element and its index.
> - Uses a range-based for loop to compute and print the sum of all elements.
>
> *[🔍 check your answer](_Solutions-2B#Use_of_1D_Arrays)*
>
<BR>


**TODO:** add something about passing a C-style array to a function, since this is what we may end up using for argument parsing in session 3B.

## Multi-dimensional arrays
In addition to one-dimensional arrays, C++ allows us to create multidimensional arrays, which are useful for representing data arranged in rows and columns (2D), or even higher-dimensional structures.
The most common case is the two-dimensional array, which you can think of as a table or matrix.

### Declaring a 2D Array:

The syntax to declair a 2D array is an extension of the one-dimensional case where we simply add a second dimension, for example we can declair a 3x4 matrix of integer 

```cpp
int matrix[3][4]
```

This declaration will create a 3x4 table of integer (3 rows and 4 columns)
```cpp
Row 0: [][][][]
Row 1: [][][][]
Row 2: [][][][]
```
> [!NOTE]
>As with 1D arrays, the dimensions need to be known at compile time
>

### Inizializing a 2D Array

We can use the same notation used for 1D Array and provide the values within nested braces such as:
```cpp
int matrix[2][3]={
  {1,2,3}
  {4,5,6}
};
```
The storage order is **row-major**, meaning the lements are store in memory row by row in a sequence. For the previous example this means the memory layout will be:
```cpp 
1 2 3 4 5 6
```

We can also omit one set of braces, C++ will fill the variable row by row: 

```cpp
int matrix[2][3]={1,2,3,4,5,6};
```

or omit the first dimension and let the compiler deduce it:
```cpp
int matrix[][3]={
  {1,2,3}
  {4,5,6}
};
```
or 
```cpp
int matrix[][3]={1,2,3,4,5,6};
```

> [!NOTE] The second dimension cannot be omitted — even if you provide all values!

### Accessing Elements

We use two indices, one specify the row and the other the column 

```cpp
matrix[0][1] = 10;  //assign 10 to the element in row 0, column 1
int number= matrix[2][0]; //assign the value at row 2, column 0 to number  
```
We have the same index rules as with 1D array:
- Rows go from 0 to rows-1
- Columns go from 0 to
- Accessing outside these ranges leads to **undefined behaviour**, usually causing runtime error

**Iterating Over a 2D Array**
Typically, two nested for loops are used: the outer loop iterates over the rows, and the inner loop iterates over the columns within each row.

```cpp
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

for (int i = 0; i < 2; ++i) {          // loop over rows
    for (int j = 0; j < 3; ++j) {      // loop over columns
        std::cout << matrix[i][j] << " ";
    }
    std::cout << std::endl;
}
```
Output:
```cpp
1 2 3
4 5 6
```

Range-based loops also work, but you must loop one dimension at a time

```cpp
for (auto& row : matrix) {     // loop over rows
    for (int value : row) {    // loop over elements inside the row
        std::cout << value << " ";
    }
}
```
The outer loop iterates over all the rows of the matrix: matrix[0] is an array or 3 int
as is matrix[1] and matrix[2]. 

so with the outer loop  
```cpp
for (auto& row : matrix)
```
we iterate **once per row**, not once per element as it was for 1D array
That means row is itself an array (of 3 ints), and to access each individual integer, we need another loop

▶️ Exercise Write a C++ program that:

	1.	Declares a 3×3 array of integers.
	2.	Initializes it with values from 1 to 9.
	3.	Uses nested for loops to print the matrix in a 3×3 layout.
	4.	Computes the sum and the average of all elements using a range-based for loop.
	5.	Prints the average and sum on the terminal.

*[🔍 check your answer](_Solutions-2B#Use of 2D Arrays)*

## Pointers

So far, we have trated simple variables (such as int, char, etc) as container: each variable occupies a well-defined area of the computer's memory and stores a value of the specified data type. 

For example: 
```cpp
int x = 10; 
```
Here, x is a *memory location* that currently holds the integer value 10. We access the value simply by using the variable’s name.

However, C++ also gives us another extremely powerful tool: **pointers**, which allow us to work directly with memory addresses rather than just the values stored in them.

A pointer is a variable that does not store a normal value, but instead stores the memory address of another variable.

In other words:

 -	A normal variable holds data (e.g., 10, 3.14, ‘A’):is a **box containing a value.**
 - 	A pointer holds the location where data is stored: is a note containing directions to **where a value is stored.** 

Just like ordinary variables, pointer variables still have an associated type: for example, a variable may have the type ‘pointer to an int’, or ‘pointer to a char’. Pointers are defined by putting a * symbol before the variable name in the variable declaration.

For example, the following are all valid pointer declarations:
```cpp
int *p1 , *p2; // pointers to 'int ' values
char *cp; // pointer to a 'char ' value
```
>[NOTE!] Just declaring a pointer variable does not mean that it points to a valid value in memory - first you must initialise it to point to something!
```cpp
int* p1; 
int val = 1000;
p1 = &val ;
```

The & symbol means ‘the address of’, so now the p1 variable points to an area of memory which holds the int value 1000. It is sometimes useful to visualise this relationship using a pointer diagram 

![Pointer diagram](assets/pointer.png)

The pointer contains the address of a variable, to access the value stored in that variable we use the **deference operator** * 
```cpp
int x = 10;
int* p = &x;
std::cout << *p;   // prints 10
std::cout<< p;     // prints the address of x e.g., 0x7ffeee6ea53c
```

 
> - p → where is the data
> - *p → what is the data
 
▶️ Exercise Write a C++ program that:
  1.	Declare an integer variable x and assign it a value.
  2.	Declare a pointer p that stores the address of x.
  3.	Print: the value of x, the address stored in p, the value obtained by dereferencing p

*[🔍 check your answer](_Solutions-2B#Use of pointers)*

## From Pointers to Array 

Now that we understand what pointers are, we can introduce the relation between arrays and pointers. Up to now, we have treated arrays as collections of elements stored in contiguous memory. But there is a subtle detail in how C++ treats array:

>Arrays are implemented by the C++ compiler using pointers. This means that the name of an array is (almost always) the address to the first element of the array. The other elements are in contiguous memory spaces following the first element.

If I declare an array of int as:

```cpp
int values[4] = {1,2,3,4}
```
*values* represent the address of the first element => *values* is equal to *&values[0]*

So the following two lines print the same address:
```cpp
std::cout << values << std::endl;
std::cout << &values[0] << std::endl;
```

Let's create the following 1D and 2D arrays

```cpp
int p1[3] = {1000 , 500 , 750};
int p2 [2][3] = {{1000 ,500 ,750} ,{100 ,200 ,300}};
```

The array variable p1 (which is in fact a pointer to an int) points to the area of memory containing the first element, the second and third elements are contained in the areas of memory immediately following this as show in figure 2a. The same concept is applied for 2-D arrays pointers (see figure 2b). This is the reason why the C++ compiler needs to know the sizes of higherdimensional arrays at compile-time: from looking at Figure 2b alone we
wouldn’t know if p2 was a 2×3 array or a 3×2 array (or indeed a 1-D array of 6 elements). Therefore, this information needs to be specified in the array declaration, and will be remembered by the compiler so that it can access the array elements correctly.

![Pointer diagram](assets/array&pointers.png)
Figure 2

By using pointer arithmetic, we have another way of accessing arrays:

```cpp
cout<< *p1       //prints 1000
cout<<*(p1+1)    //prints 500
cout<<*(p1+2).   // prints 750 
```

In general *(arrayName + i) is the same as arrayName[i]


## Passing Arrays to Functions: 

Arrays can be passed as arguments to functions, just like any other variable. However, all array arguments to functions are treated as pass-by-reference. The reason for this is that arrays are in fact pointers.

>[NOTE!] When you pass an array to a function, you are not passing the entire array, only the address of its first element.

The syntax for passing array arguments to functions is:

```cpp
void func (int x[]) {...}
```
or 

```cpp
The syntax for passing array arguments to functions is:
1 void func (int x[][3]) {...}
```

>[NOTE!] For 1-D arrays we don’t need to specify the array size when defining the function header but for 2-D arrays we do need to specify at least the second array dimension. 

As an example: 
```cpp
#include <iostream>

void printArray(int arr[], int size) {
    for (int i = 0; i < size; ++i) {
        std::cout << arr[i] << " ";
    }
    std::cout << std::endl;
}

int main() {
    int values[5] = {1, 2, 3, 4, 5};
    printArray(values, 5);   // only the address of values[0] is passed
}
```
Because the array decays into a pointer when passed to a function:
 - The pointer knows only where the array starts,
 - But not how long it is,
 - Nor how much memory belongs to it.

>[NOTE!]
>Calling sizeof inside the function will not help: 
>```cpp
>void printArray(int arr[]) {
>    std::cout << sizeof(arr);     // prints 8 on a 64-bit system
>}
>```
>*arr* is converted to a pointer so this prints the size of the a pointer and not the size of the original array!

➡️ We must always pass the size explicitly to the function.
```cpp
void printArray(int arr[],int arraySize) {
    ...     
}
```
**Modifying the Array in a Function**
Because the function receives a pointer to the array’s first element, any change to arr[i] inside the function modifies the original array.
Example 

```cpp
void increment(int arr[], int size) {
    for (int i = 0; i < size; ++i) {
        arr[i] += 1;
    }
}

int main() {
    int nums[3] = {10, 20, 30};
    increment(nums, 3);

    // nums is now {11, 21, 31}
}
```
▶️ Exercise Write a C++ function that computes the average of a 5x4 matrix of doubles   
*[🔍 check your answer](_Solutions-2B#Use of matrix)*


## Limitations of C-Style array

**Fixed size limitation:** Once a C-style array is declared, its size cannot be changed.**

  >- The size must be known at compile time
  >- You cannot add or remove elements
  >- You cannot resize the array during execution

**Lacks of bound checking:** C-style arrays do not perform any boundary checks. 
```cpp
int myArray[10];
myArray[100] = 5;   // ❌ Compiles, but is WRONG
```  
Accessing `myArray[100]` it is allowed by the compiler but the program accesses memory that does not belong to the array so it leads to undefined behavior/crashes (a major
  security vulnerability) runtime.

**➡️ This is one of the most dangerous aspects of C-style arrays.**

## Modern C++ Alternatives:
  - **std::vector:** It is  is the standard dynamic and resizable container in modern C++  for general use.
  - **std::array:** is a modern, safer alternative for fixed-size arrays that provides bounds checking and modern interface features. 



So far, we have worked mainly with 
While these are fundamental, modern C++ provides a rich set of higher-level data structures designed to make programs safer, clearer, and easier to maintain.

These data structures are part of the Standard Template Library (STL).

# STL Containers

So far, we have worked mainly with basic data types (int, float, char, etc.) and C-style arrays.

While these are fundamental, modern C++ provides a rich set of higher-level data structures designed to make programs safer, clearer, and easier to maintain.

These data structures through the Standard Template Library (STL), which includes a set of containers e extremely useful and very widely used. These include:

- `std::vector<...>`: a *template class* used to hold a dymically-sized container of any other type

- `std::array<...>` a *template class* used to hold a fixed-sized container of any other type
- `std::string`: a *class* to hold dymically-sized container of characters, used to represent *text*

We will cover *classes* and *templates* in more detail later in the course.
For now, we will simply look at how to use them.


## The `std::vector` class

The `std::vector` class is used to store a *dymically-sized* array of items of
some data type. Here, dynamically-sized means the size of the vector can be
modified while the program is running (in contrast to *fixed-sized arrays*,
whose size is set at compile time, and cannot be changed later while the
program is running). 


The `std::vector` class is part of the [C++ Standard Template
Library](https://www.geeksforgeeks.org/the-c-standard-template-library-stl/)
(STL), and is an example of a [template
class](https://www.geeksforgeeks.org/cpp/templates-cpp/): it is a *generic*
container, which can be used to contain other data types. 

To use it, we need to *include* the `<vector>` header file:
```cpp
#include <vector>
```
The other main difference is the way the class is *declared*. In particular, we
need to specify the *type* of the elements to be stored in the vector within
angled brackets (`<>`):

| code | description |
|----|----|
| `std::vector<int> ivec;` | Declare an empty vector of `int` |
| `std::vector<float> fvec;` | Declare an empty vector of `float` |
| `std::vector<std::string> svec (10);` | Declare a vector of `std::string`, with 10 elements |
| `std::vector<int> ivec (20, 0);` | Declare a vector of `int` of size 20, all initialised to zero |

The *contained* data type is part of the type of a `std::vector`:
- `std::vector` itself is not a type &ndash; you cannot create a variable of type
  `std::vector`.
- `std::vector<float>` is a proper data type.

We will learn more about templates (much) later in the course.

Below some examples of how to declare and use a vector

```cpp
std::vector<float> vec (10, 0.0); // Creates a vector named 'vec' 
                                  // containing 10 elements,
                                  // each initialised to the value 0.0f
int n = vec.size();               // Return the the number of elements
                                  // in the vector and assign it to n  (here, n = 10)

if (vec.empty()) ... // Checks whether the vector is empty (i.e. contains zero elements)
float val = vec[3]; // Assigns the the element at index 3 (fourth element) to 'val'


vec[2] = 5; // Assigns 5 to the element at index 2 (third element)

vec.clear();  // Removes all elements from the vector
              // After this call, vec.size() == 0
```
>[NOTE!] 
> Access via vec[i] does not perform bounds checking.
> Safer access can be achieved using **vec.at(i)**, which throws an exception if i is out of range.

To loop over all elements (e.g. to print each element)

```cpp
for (int i=0; i<vec.size(); i++)
  std::cout<<vec[i]<<' ';
std::cout<<endl;
```

[NOTE!] When you declare a vector such as : 
```cpp
std::vector<int> vec;
```
**The size of vec is 0**

This declaration creates an empty vector:
- No elements are stored
- No memory is allocated for elements
- vec.size() returns 0
- vec.empty() returns true

**Attempting to access elements at this point (e.g. vec[0]) results in undefined behaviour.**


To add new elements to a vector, we can use [the `push_back()` method](https://www.geeksforgeeks.org/cpp/vector-push-back-cpp-stl/) which  *appends* the given value to the end of the vector, making the vector *grow*
  in size by one element as a consequence: 
  ```cpp
  std::vector<int> vec;

  vec.push_back (1);
  vec.push_back (6);
  vec.push_back (10);

  // vec now has size 3:
  std::cout << "vec now has size " << vec.size() << "\n";
  ```

In addition to adding elements with push_back(), std::vector provides methods to remove elements: 
[The `pop_back()` method](https://www.geeksforgeeks.org/cpp/vector-pop-back-in-cpp-stl/)
  removes the last element, shrinking the vector by one.

```cpp
std::vector<int> v = {1, 2, 3};
v.pop_back();   // removes the value 3
```

After this operation:
- the size of the vector is reduced by one
- the remaining elements keep their relative order

>[NOTE!] Important: calling pop_back() on an empty vector results in undefined behaviour.
Always check whether the vector is empty using the [The `empty()` method](https://www.geeksforgeeks.org/cpp/vector-empty-in-cpp-stl/) before accessing or removing elements.

[The `resize()` method](https://www.geeksforgeeks.org/cpp/vector-resize-c-stl/)
  can be used to grow or shrink the vector to the desired size, optionally
  setting any newly-added elements to the value specified:
  ```cpp
  std::vector<int> vec = { 3, 6, 9, 12, 15 };

  vec.resize (3);
  // vec now contains { 3, 6, 9 }

  vec.resize (6, 4);
  // vec now contains { 3, 6, 9, 4, 4, 4 }
  ```

<br>

> ▶️ Write a main that declare a vector of `int`, promt the user to enter a series of 3 integers on the terminal. Read in these values using `std::cin`, and *append* them to your vector using the `push_back()` method. Your program should then report the number of elements in the vector, their sum, and their product. 

*[🔍 check your answer](_Solutions-2B#Vector example)*

### Passing a std::vector to a function

A std::vector is a C++ object. When passing it to a function, it can be passed:
- **By value** → makes a full copy (expensive) (e.g., `void print (vector<int> vec)`)
- **By reference** → no copy, allows modification (e.g., `void print (vector<int>& vec)`)
- **By const reference** → no copy, read-only access (recommended when not modifying) (e.g., `void print (const vector<int>& vec)`)

**Best practice** → Pass vectors by const reference unless the function needs to modify them.

> ▶️ Write a function that returns the mean value of a std::vector<int>, and a main() function that declares a vector of four integers initialised to {1, 2, 3, 4}, computes the mean, and prints the result.

*[🔍 check your answer](_Solutions-2B#Vector as paramter)*

<br>

Look online for further details about the `std::vector` class
([cppreference](https://en.cppreference.com/w/cpp/container/vector),
[cplusplus](https://cplusplus.com/reference/vector/vector/),
[GeeksForGeeks](https://www.geeksforgeeks.org/vector-in-cpp-stl/), ...)



## The `std::array` class 

The `std::array` class is part of the C++ Standard Template Library (STL)  and is used to store a *fixed-size* array of items of the some data type. 
Like std::vector, it is a template class, but, unlike `std::vector`, the size of a `std::array` must be known at compile time and cannot be changed while the program is running.

In this sense, `std::array` plays a role similar to C-style arrays, but with important advantages: it is a proper C++ object and provides a safer and more modern interface.

To use it, we need to include the <array> header file:

```cpp
#include <array>
```
When declaring a std::array, we must specify two template parameters:
- the type of the elements
- the number of elements (the size)

```cpp
std::array<type, size>
```

**Declaring a std::array

```cpp
std::array<int, 5> iArr;  //Declare an array of 5 int (uninitialised)

std::array<float, 10> fArr;  //Declare an array of 10 float (uninitialised)

std::array<int, 4> myArr = {1, 2, 3, 4}; //Declare and initialise an array of integers
```

Key differences from `std::vector`:
- The size is fixed at compile time
- The size cannot be changed
- No push_back(), pop_back(), or resize() methods can be applied

However, `std::array` still:
- Knows its own size through `myArray.size()`
- Supports bounds-checked access using `myArr.at(i)` method to access the elements 

>[NOTE!]`arr.empty(`) always returns false, unlike `std::vector`, a std::array is never empty (unless its size is 0, which is rarely useful).

Like `std::vector`, `std::array` is a C++ object and can be passed to a function by value, by reference, or by const reference.

> ▶️ Write a function that computes and returns the max value of a
std::array<int, 5>. In main(), declare a std::array<int, 5> initialised to {1, 2, 3, 4, 5}, call the function, and print the result.

*[🔍 check your answer](_Solutions-2B#Vector as paramter)*

## The range-based `for` loop

Iterating over *containers* (such as a `std::vector` or `std::array`) is such a common operation that modern C++ introduced a simpler and safer way to do this: the [range-based for loop](https://www.geeksforgeeks.org/range-based-loop-c/), which looks something like this:

```cpp
for (auto item : vec)
  statement;
```

- the `for` keyword declares the start of the loop
- `vec` is the *container* (e.g. a `std::vector`) whose elements we wish to iterate over
- `item` is the variable that will contain a *copy* of each element for processing within the loop
- `auto` is a special keyword, requesting that the compiler *deduce* the type of `item` from the context. 
  > 🎓 Technically, what we need to specify here is the
  > *type* of `item`, but the `auto` keyword means we can leave it up to the compiler to work this out, based on the type of element stored in `vec`.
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

This form of looping is not only cleaner, it is also more *expressive* (it's more obvious that we are iterating over the container) and *safer* (less chance of us making mistakes with the bounds checks, etc). The recommendation is to always use a range-based `for` loop where appropriate, and only use a standard `for` loop in the (rare) cases where a range-based `for` loop can't be used (for example, if you need access to the *index* of each element within the loop, as we did in the previous example).

> ▶️ Write the following functions
>- A function that prompts the user to enter the size of the >vector and each element. Stores the values in a vector, and returns it.
>- A function that takes a vector of integers as input and returns the product of its elements.
>- A function that takes a vector of integers as input and returns the index of the minimum element in the vector.
>
>Write a main() function that creates the vector using the input function,	calls the two functions above and	prints the product of the elements and the index of the minimum value.
>
>**Use the appropriate form of for loop depending on the task.**

*[🔍 check your answer](_Solutions-2B#Loop for Vector)*

## The `std::string` class

So far, we have worked mainly with basic data types and containers such as `std::vector` and `std::array`. When dealing with textual data, however, C++ provides a dedicated and much safer container: `std::string`.

A `std::string` represents a sequence of characters whose size can change dynamically while the program is running. Unlike C-style strings (char[]), `std::string` automatically manages memory and keeps track of its own length, making it far easier and safer to use.

To use this class, we need to *include* the `<string>` *header*:
```cpp
#include <string>
```
We can then declare a string called `mesg`:
```cpp
std::string mesg;
```
or declare a string called `mesg`, initialised with the content "hello":
```cpp
std::string mesg = "some text";
// or equivalently:
std::string mesg ("some text");
```

<br>

> ▶️ Write a program that declare a string called `name`. Initialise it to your
> own name, then use it to print out the greeting `Hello NAME!` (substituting
> NAME with your own name). 

[🔍 check your answer](_Solutions-2B#String initialization)
<br>

We can retrieve the length of the string (as an integer), or check whether
it is empty (zero-length):
```cpp
mesg.size();
// or equivalently:
mesg.length();
// check if empty:
if (mesg.empty()) ...
```

> [!NOTE]
> **The dot operator**
> 
> In the previous example, you will have noticed the use of syntax of this form:
> ```cpp
> mesg.size();
> ```
> 
> We are using the [*dot
> operator*](https://www.geeksforgeeks.org/dot-operator-in-cpp/), which provides
> direct access to members of an *object*. It takes this general form:
> ```
> variable.member
> ```
> where `variable` is an *instance* of an object (a *class* or *struct* &ndash;
> we'll cover these later), and `member` is a variable or function that is a
> *member* of that object
> 
> We will cover this in detail in future sessions. For now, it is sufficient to
> think of the dot operator as a kind of possessive: `variable`'s `member` (or
> the `member` of `variable`). For example, `mesg.size()` is equivalent to:
> `mesg`'s `size()`

<br>

> ▶️ Write a program that declare a string called `name`. Set its value by
> reading from the terminal (with a suitable prompt!), then use a single
> `std::cout` line to print out a message of the form:
> ```
> The word "INPUT" contains 5 characters.
> ```
> where `INPUT` was the string entered by the user.

> [!TIP]
> You may be wondering how to print out inverted commas `"`, given that this is
> the symbol used to delimit the string. This is another case where the escape
> `\` symbol comes in handy: you can use the *escape sequence* `\"` to print
> out inverted commas *without* terminating the string. 

[🔍 check your answer](_Solutions-2B#String length)

<br>

We can retrieve a single character at index `n`:
```cpp
mesg[n];
```
> [!IMPORTANT]
> **Array indexing**
>
> Note that the first character in the string is at index `0`. This differs
> from Matlab, where the first element is at index `1`. Starting at zero is how
> arrays are indexed in many (if not most) programming languages.
>
> This means that for a vector `vec` of size `N`:
> - the first element is at `vec[0]`
> - the last element is at `vec[N-1]` (or alternatively: `vec[vec.size()-1]`)
>
> What happens if you use an index less than zero, or greater than `N-1`?
> - there is [no bounds checking](https://www.geeksforgeeks.org/accessing-array-bounds-ccpp/) (by default) in C++!
> - an *out-of-bounds access* leads to so-called [undefined behaviour](https://en.wikipedia.org/wiki/Undefined_behavior):
>   - the program may run fine with no visible side-effects
>   - the program may crash
>   - the program may run fine at that point, but crash later
>
> An out-of-bounds access can be exploited by hackers, and is [the biggest
> security risk in software](https://www.theregister.com/2023/06/29/cwe_top_25_2023/)!

We can set the character at index `n` to the letter `a`:
```cpp
mesg[n] = 'a';
```

> [!IMPORTANT]
> Note the use of *single* inverted commas (`'`) to enclose single
> characters, and *double* inverted commas (`"`) for full strings. 
> This is important: single characters are of type `char`, while full strings are
> *arrays* of `char`: they are fundamentally different types.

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
mesg + " How are you?";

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

To find the index of the first occurence of a given sub-string:
```cpp
auto n = mesg.find ("World");
// note: this returns the special value 'std::string::npos' if no match found
```

We can extract a substring from an existing `std::string` using [the `substr()`
method](https://www.geeksforgeeks.org/cpp/substring-in-cpp/):
```cpp
std::string filename = "myfile.txt";
std::cout << "substring of size 3 starting from 7th character is: \"" << filename.substr (7,3) << "\"\n";
```

<br>

> ▶️ Write a program to promt the user for a filename, then read the filename
> from standard input into a `std::string`. Check whether the file ends with a
> `.txt` extension, and print out the filename with the `.txt` suffix removed
> (i.e. without the last 4 characters). 

<br>

[🔍 check your answer](_Solutions-2B#String example)

The `std::string` class offers a lot more functionality than presented here.
However, the information above should already provide you with the necessary
tools to tackle most tasks. For full details, have a look online
([cppreference](https://en.cppreference.com/w/cpp/string/basic_string),
[cplusplus](https://cplusplus.com/reference/string/string/),
[GeeksForGeeks](https://www.geeksforgeeks.org/strings-in-cpp/), ...)


### Better string formatting: `std::format()`

**TODO**


## The `std::vector` class

The `std::vector` class is used to store a *dymically-sized* array of items of
some data type. Here, dynamically-sized means the size of the vector can be
modified while the program is running (in contrast to *fixed-sized arrays*,
whose size is set at compile time, and cannot be changed later while the
program is running). It can be used in a similar way to the `std::string`
class. 

The `std::vector` class is part of the [C++ Standard Template
Library](https://www.geeksforgeeks.org/the-c-standard-template-library-stl/)
(STL), and is an example of a [template
class](https://www.geeksforgeeks.org/cpp/templates-cpp/): it is a *generic*
container, which can be used to contain other data types. 

To use it, we need to *include* the `<vector>` header file:
```cpp
#include <vector>
```
The other main difference is the way the class is *declared*. In particular, we
need to specify the *type* of the elements to be stored in the vector within
angled brackets (`<>`):

| code | description |
|----|----|
| `std::vector<int> ivec;` | Declare an empty vector of `int` |
| `std::vector<float> fvec;` | Declare an empty vector of `float` |
| `std::vector<std::string> svec (10);` | Declare a vector of `std::string`, with 10 elements |
| `std::vector<int> ivec (20, 0);` | Declare a vector of `int` of size 20, all initialised to zero |

The *contained* data type is part of the type of a `std::vector`:
- `std::vector` itself is not a type &ndash; you cannot create a variable of type
  `std::vector`.
- `std::vector<float>` is a proper data type.

We will learn more about templates (much) later in the course.


Usage is otherwise similar to the `std::string` class:
```cpp
std::vector<float> vec (10, 0.0);
int n = vec.size();
if (vec.empty()) ...
float val = vec[3];
vec[2] = val;
vec.clear();
```

The `std::vector` class does however have a few other methods that are
important to know about:

- [The `push_back()`
  method](https://www.geeksforgeeks.org/cpp/vector-push-back-cpp-stl/)
  *appends* the value provided to the end of the vector, making the vector *grow*
  in size by one element as a consequence: i
  ```cpp
  std::vector<int> vec;

  vec.push_back (1);
  vec.push_back (6);
  vec.push_back (10);

  // vec now has size 3:
  std::cout << "vec now has size " << vec.size() << "\n";
  ```
- [The `pop_back()` method](https://www.geeksforgeeks.org/cpp/vector-pop-back-in-cpp-stl/)
  removes the last element, shrinking the vector by one.
- [The `resize()` method](https://www.geeksforgeeks.org/cpp/vector-resize-c-stl/)
  can be used to grow or shrink the vector to the desired size, optionally
  setting any newly-added elements to the value specified:
  ```cpp
  std::vector<int> vec = { 3, 6, 9, 12, 15 };

  vec.resize (3);
  // vec now contains { 3, 6, 9 }

  vec.resize (6, 4);
  // vec now contains { 3, 6, 9, 4, 4, 4 }
  ```

<br>

> ▶️ Modify your code (or create a new project) to declare a vector of `int`.
> Promt the user to enter a series of 3 integers on the terminal. Read in these
> values using `std::cin`, and *append* them to your vector using the
> `push_back()` method. Your program should then report the number of elements
> in the vector, their sum, and their product. 

<br>


Look online for further details about the `std::vector` class
([cppreference](https://en.cppreference.com/w/cpp/container/vector),
[cplusplus](https://cplusplus.com/reference/vector/vector/),
[GeeksForGeeks](https://www.geeksforgeeks.org/vector-in-cpp-stl/), ...)


### The range-based `for` loop

Iterating over *containers* (such as a `std::vector`) is such a common
operation that modern C++ introduced a simpler and safer way to do this: the
[range-based for loop](https://www.geeksforgeeks.org/range-based-loop-c/),
which looks something like this:

```cpp
for (auto item : vec)
  statement;
```

- the `for` keyword declares the start of the loop
- `vec` is the *container* (e.g. a `std::vector`) whose elements we wish to iterate over
- `item` is the variable that will contain a *copy* of each element for processing within the loop
- `auto` is a special keyword, requesting that the compiler *deduce* the type
  of `item` from the context. 
  > 🎓 Technically, what we need to specify here is the
  > *type* of `item`, but the `auto` keyword means we can leave it up to the
  > compiler to work this out, based on the type of element stored in `vec`.
- `statement` is the code to execute for each iteration (for each element in `vec`)

In the example below, we iterate over the contents of `vec`, and print out each
element on its own line:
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

This form of looping is not only cleaner, it is also more *expressive* (it's
more obvious that we are iterating over the container) and *safer* (less
chance of us making mistakes with the bounds checks, etc). The recommendation
is to always use a range-based `for` loop where appropriate, and only use a
standard `for` loop in the (rare) cases where a range-based `for` loop can't be
used (for example, if you need access to the *index* of each element within the
loop, as we did in the previous example).

# Introducing Basic STL Algorithms

## The Philosophy of the STL

A central design principle of the C++ Standard Template Library (STL) is **separation of concerns**.
Rather than combining data storage and operations into a single component, the STL clearly separates responsibilities into three distinct parts:
- Containers -> to store the data
- Algorithms -> to operate on the data
- Iterators -> to connect Containers and Algorothms 

### Containers: Store Data
Containers are responsible only for storing and managing data.
They decide:
- how elements are stored in memory,
- how memory is allocated and deallocated,
- how elements are accessed.

Examples include: `std::vector`, `std::array`, `std::list`, `std::string`

Containers do not implement operations such as sorting, searching, or counting. Their responsiility is purely data storage and access.

### Algorithms: Operate on Data
Algorithms perform operations on sequences of elements, such as:
- searching (std::find)
- counting (std::count)
- sorting (std::sort)

Crucially, algorithms:
- do not know which container they are operating on,
- do not manage memory,
- operate only on ranges of elements.

This makes algorithms reusable and independent of the underlying data structure.

### Iterators: Connect Containers and Algorithms

Iterators act as the bridge between containers and algorithms. They:
- provide a uniform way to access elements,
- are smart pointers that allow algorithms to traverse container elements,
- hide the container’s internal memory layout.

As an example the following instruction sorts the elements of the container *v* from beginning to end, provided the container supports random-access iterators.

```cpp
std::sort(v.begin(), v.end());
```

Common random-access iterators: 
- `begin()` and `end()` return pointers to the first and past the last elements of *v*.
- `cbegin()` and `cend()`: they behave like begin() and end(), but do not allow modification of the elements.

<br>

>[NOTE!]The STL favours *generic programming*, enabling a small set of algorithms to work across many data structures. STL algorithms are implemented using templates, which means 
>- algorithms are not tied to a specific container type
>- the same algorithm can operate on different containers
>- only a required interface must be provided

 **Not all algorithms work with all containers, each algorithm specifies the type of iterators it requires (e.g. random-access, bidirectional).**

- Efficiency and Reliability: Discuss that STL algorithms are highly optimized
  and battle-tested, making them safer and more efficient than writing custom
  loops for common tasks.

## Efficiency and Reliability of STL Algorithms
STL algorithms are designed to be:
- Highly optimized: Implemented by experts and tuned for performance.
- Battle-tested: Used and tested across millions of lines of production code.
- Reliable: Carefully specified by the C++ standard and extensively validated.
- Clear and expressive; Code states what is being done, not how.

Use STL algorithms whenever a suitable one exists.
They are safer, clearer, and typically more efficient than custom loops.

## Basic Non-Modifying Algorithms
Non-modifying algorithms are STL algorithms that do not change the contents of a container or size.
They examine elements, compute values, or search for information, but leave the original data unchanged.

These algorithms are typically used to:
	•	search for elements
	•	count occurrences
	•	test conditions
	•	compute simple properties of a container

Examples (given a container *v*):
- `std::count(v.begin(), v.end(), value)` : Counting occurrences of a specific value.
- `std::find(v.begin(), v.end(), value)`: Locating the first occurrence of a value, returning an iterator to that element orcthe end iterator of the range (e.g. `v.end()`).
` if not found.

```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main()
{
    std::vector<int> v = {1, 2, 3, 2, 4, 2};

    int n = std::count(v.begin(), v.end(), 2); //count the number of 2 in v
    std::cout << "Number of 2s: " << n << std::endl;

    auto it = std::find(v.begin(), v.end(), 8); //Searches for the first occurrence of 8.  
    if (it != v.end()) {
        std::cout << "Value found: " << *it << std::endl;
    } else {
        std::cout << "Value not found" << std::endl;
    }
}
```
<br>

>▶️ Write a C++ program that declares an empty std::vector<int> and repeatedly prompts the user to enter integer values from the terminal. Input should continue until the user enters the character q, at which point input terminates.
>
>Once the input phase is complete, the program should count how many times the value 4 appears in the vector and print the result. Use an appropriate STL algorithm to perform this operation.
>
>Next, the program should search for the first occurrence of the value 7 in the vector. If the value is found, print both the value and its index within the vector; if it is not found, print an appropriate message indicating that the value does not occur in the vector.
>
>You should organise your program using functions where appropriate, pass vectors safely to functions, and use iterators to traverse the container.

[🔍 check your answer](_Solutions-2B#Non Modifying Algorithms)

## Basic Modifying Algorithms

Modifying algorithms are STL algorithms that change the contents or the order of elements in a container. Unlike non-modifying algorithms, these operations alter the data stored in the container.

They
- are commonly used to reorder elements (e.g. sorting, reversing), transform values, replace specific values. 
- operate on a range of elements defined by iterators,
- usually return void or an iterator,
- require non-const iterators, since elements are changed.

### std::sort`
The foundational sorting algorithm for efficient ordering of
elements, sorts the elements in a range into ascending order. 
```cpp
std::sort(v.begin(), v.end());
```


- `std::erase`: necessary to remove elements from a vector.
- `std::sort`: The foundational sorting algorithm for efficient ordering of
  elements.

- `std::reverse`: Reversing the order of elements in a range.
- `std::transform`: Applying a function to every element and storing the result
  elsewhere (often in a different vector).
- `std::replace`: Replacing all occurrences of one value with another.




**TODO: make sure to have a small section about `auto`, picking up the thread from previous mentions of the keyword in prior sessions.** 
