[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

In the previous section, we introduced the concept of *classes*. These are the defining feature of *Object-Oriented Programming* (OOP), and are a core part of many programming languages (C++, C#, Java, Python, Ruby, TypeScript, Kotlin, Swift, R, and even Matlab). They provide a *framework* that allows us to arrange our code into relatively independent, but interacting *objects* to represent the different components of our program.

In this session, we will cover classes in more detail, and go over some fundamentals principles of Object-Oriented Programming.


# Classes in more detail

The concept of classes and objects can seem very abstract at first. To make effective use of classes (and hence OOP), it is important to get a sense of what types of components they can represent, and how these components can be combined to solve more complex problems.

In the context of object-oriented programming, an object consists of:
- *attributes* or *data members*
- *methods* or *member functions* to perform *actions* with these attributes

*Access specifiers* (*public*, *private*) provide a means to control access to each object's *attributes* and *methods*. Typically, *public methods* provide a set of *actions* that the class designer has decided to make available: these constitute the *public interface* necessary to interact with the object in an intuitive way. The *attributes* are typically kept *private* as they are considered to form the internal *implementation* of the object: users of the class should not need to know about the details of the implementation. In this way, the *public interface* can ensure allow users to use the object safely, while ensuring the integrity and self-consistency of the object's internal data structure (sometimes referred to as its *state*).

The class is a *type*: it provides a *blueprint* for *objects* of that type. In this context, an *object* typically refers to an *instance* of that class. As an analogy, a class is like a cookie cutter, while objects of that type are the cookies created from that cookie cutter.

A large part of the art of object-oriented programming is the ability to identify semi-independent components of a larger problem, and express them as different objects that interact in well-defined and controlled ways.

Before going any further, let's go over the main principles again.

## Defining and Using Classes (recap)

### Class Definition

A class is defined using the `class` keyword, followed by the name of the class (remember this is a *type* name), and the class contents within braces, with a final closing semicolon:
```cpp
class MyClass {   // <- class declaration with its name
  public:    // <- access specifier: declarations that follow are public

    void  init (float data, int n);         // <- method (member function)
    void  set_data (float data) { m_data = data; }  // <- setter method, with inline definition
    float get_data () const { return m_data; }      // <- const getter method, with inline definition

  private:    // <- access specifier: declarations that follow are private

    float m_data;    // <- attributes
    int   m_number;  // <- attributes can be different types
};
```
- Data members are declared as they would be elsewhere: type following by name.
- We can have as many *attributes* (data members) as required.
- Member functions or *methods* are declared as regular functions, but within the *scope* of the class.
- As for regular functions, methods can have any return type, and take any number of arguments.
- Methods can be defined *inline* within the class declaration itself, or separately, either within the same header (if suitably labelled as `inline`) or within a separate `cpp` file.
- Within a method, class members can be accessed directly, and refer to the current object's specific members.
- Methods can also be designated as `const` to signal that invoking the method will not modify any of the corresponding object's attributes &ndash; a guarantee that is enforced by the compiler. This is done by placing the `const` keyword after the method's prototype (after the argument list, but before the closing semicolon or definition if inline).
- *Accessor* or *getter* methods refer to public methods whose purpose is to safely retrieve the values of private data members. These will typically be designated as `const` methods.
- *Mutator* or *setter* methods refer to public methods used to safely modify the values of private data members, often including validation logic. These cannot be `const` methods as they are explicitly designed to modify the object's *state*.

### Using classes

An *instance* of a class can be declared as any other type, and given a suitable name:
```cpp
MyClass obj;
```
Public members (*attributes* or *methods*) can be accessed or invoked using the [dot operator](https://www.geeksforgeeks.org/dot-operator-in-cpp/) for any instance, but *not* private members:
```cpp
obj.set_data (1.2);          // <- OK, invokes setter method
auto val = obj.get_data();   // <- OK, invokes const getter method, leaves obj unmodified
std::cout << obj.m_name;     // <- ERROR: m_name is private and cannot be accessed in this context
```


## The class constructor

When designing classes, we also need to pay close attention to what happens when an object is first instantiated (created), when it is copied, and when it is destroyed. Object-oriented programming allows the programmer to specify exactly what happens by defining special methods that are implicitly invoked when required.

The first such method is the class constructor. It is implicitly invoked when the object is first created (instantiated), as soon as the memory required to hold its contents has been allocated:
```cpp
MyClass obj;     // <- implicitly calls the default constructor
```

### The default constructor

The default constructor's primary purpose is to initialise the class attributes to sensible default values, ensuring that the object starts in a state that we know is self-consistent and as expected. It is declared like this:
```cpp
class MyClass {
  public:

    // default constructor:
    MyClass ()
      : m_data (0.0), m_number (0)    // <- member initialiser list (optional)
      {
        // Body of constructor:
        // any other action that might be required can go here
      }

    ...
  private:
    float m_data;
    int   m_number;
};
```
Note:

- The default constructor is declared as a method with *no return type*, bearing the name of its class, with an *empty argument list*.

- Immediately before the body of the constructor, we can use an *initialiser list* to initialise each attribute of the object.
  - The initialiser list starts with a colon (`:`), followed by a comma-separated list of attributes, each with their target values specified in brackets (this actually invokes the *constructor* of each attribute).
  - Attributes must be initialised in the same order as they are declared in the class
  - We can initialise as many attributes as required: not all attributes might need to be initialised.
  - The initialiser list is optional and can be omitted altogether. However, if members do need to be initialised, it is best practice to do so in the initialiser list if possible.

- The body of the constructor can contain code like any other method. This can be used to perform initialisations that might require some logic or computation, and might therefore be too complex for the list initialiser.
  - We can `return` from the constructor, but without a value: it does not return anything.
  - If an error occurs, the only way of reporting this to the surrounding code is by [throwing an exception]((3A)-Working-with-files,-command-line-arguments,-and-error-handling#throwing-exceptions).

Having defined the constructor, we can now use objects of that type in the knowledge that its attributes have been initialised to well-defined, sensible values:

```cpp
MyClass obj;
std::cout << obj.get_data() << "\n";     // <- will print out 0 as expected
```

### Parameterised constructors

In addition to the default constructor, OOP also allows other constructors to be defined, which provides a way to pass arguments to our constructor. To illustrate, the following example defines an additional constructor that allows both attributes to be set:
```cpp
class MyClass {
  public:
    // default constructor:
    MyClass () : m_data (0.0), m_number (0) { }

    // parameterised constructor;
    MyClass (float data, int number)       // <- accepts to arguments of type float & int
      : m_data (data), m_number (number)   // <- arguments can be used in initialiser list
      {
        // body of constructor can be left empty, 
        // or used for more complex logic if required
      }

   ...
};
```

The example above defines both a default constructor, *and* a [parameterised constructor](https://www.geeksforgeeks.org/cpp/parameterized-constructor-in-cpp/) (an example of [function overloading]((2A)-Functions#function-overloading)) to allow us to set both of our object attributes immediately at the point of instantiation:

```cpp
MyClass obj (1.4, 3);     // <- uses the parameterised constructor
```

### Parameterised constructor with default arguments

Parameterised constructors can also be combined with [default arguments]((2A)-Functions#default-arguments). Where relevant, this allows us to define a single constructor instead of two or more. For example, imagine we have 3 constructors for our `MyClass` class:
- default constructor (no argument)
- parameterised constructor with a single `float` argument
- parameterised constructor with 2 arguments, `float` & `int`

This might look like this:
```cpp
class MyClass {
  public:
    MyClass () : m_data (0.0), m_number (0) { }
    MyClass (float data) : m_data (data), m_number (0) { }
    MyClass (float data, int number) : m_data (data), m_number (number) { }

  ...
};
```
This can be simplified using default arguments, while providing the same functionality:
```cpp
class MyClass {
  public:
    MyClass (float data = 0.0, int number = 0) : m_data (data), m_number (number) { }

  ...
};
```

### Default value initialisation vs. constructors

[As was the case with `struct` types]((4A)-User-defined-data-types:-struct,-enum,-type-aliases#specifying-default-values-for-struct-members), default values can also be specified for specific attributes within the class declaration, for example:
```cpp
class MyClass {
  ...

  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```
Unless otherwise specified, these are the values that these attributes will be initialised to when constructing an object of this type. If one or more constructor is also declared, it can override these default values in its initialiser list (the constructor's value takes precedence). On the other hand, if any of these members are not listed in the initialiser list, the default values specified in-class will be used. This can be useful to specify default values for some attributes that are common across multiple different constructors, avoiding the need to specify them in the initialiser list for every constructor (thus avoiding code duplication and reducing scope for errors).

### The implicitly-declared default constructor

If we do not declare any constructors for our class, a default constructor will nonetheless be automatically generated for us: this is the [implicitly-declared default constructor](https://www.learncpp.com/cpp-tutorial/default-constructors-and-default-arguments/). It performs the bare minimum actions: it takes each attribute in the order declared in the class, and default-constructs each member. For plain old data types (e.g. `int`, `float`, etc), this will leave their values uninitialised (unless default values have been provided in-class, as above). For more complex data types that are themselves `struct` or `class` types, they will be initialised using their own default constructor (e.g. `std::string`, `std::vector`, ...). Hence, if our class contains only well-behaved data types with sane default constructors, we can often rely on the implicit-declared default constructor.

If our class contains plain old data types, we can rely on default member initialisation if no further logic or computation is required at the point of initialisation. For example:
```cpp
class MyClass {
  ...

  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```
For the above class, we may not need to define a default constructor if the implicitly-declared default constructor is already sufficient for our needs.

> [!NOTE]
> Declaring *any* constructor for our class disables the generation of the implicitly-declared default constructor. This can be surprising! For example, the following class will have no default constructor:
> ```cpp
> class MyClass {
>   public:
>     MyClass (float data, int number) : m_data (data), m_number (number) { }
>
>   private:
>     float m_data = 0.0;
>     int   m_number = 0;
> };
> ```
> You can verify by trying to instantiate an object of this type:
> ```cpp
> MyClass obj;   // <- ERROR: will not compile!
> ```
> This may be unexpected, especially since the implicitly-declared default constructor would be well-defined in this case. You can get around this by creating an *explicitly defaulted constructor*, as outlined below.


### Explicitly defaulted or deleted constructors

In many cases, we would be happy to rely on the implicitly-declared default constructor, but because we have added another parameterised constructor, its generation has been disabled. To get around this, we can explicitly request the addition of the [defaulted default constructor](https://www.geeksforgeeks.org/cpp/explicitly-defaulted-deleted-functions-c-11/):
```cpp
class MyClass {
  public:
    MyClass () = default;   // <- explicitly defaulted default constructor
    MyClass (float data, int number) : m_data (data), m_number (number) { }

  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```

In fact, it is good practice to always do this when we rely on the defaulted default constructor, even when we do not strictly need to (e.g. because no other constructors have been declared): it makes our intention to rely on the defaulted default constructor more explicit.

Likewise, we may at times wish to *disable* the defaulted default constructor. This is rarely required, and only makes sense in situations that are more complex than we have covered so far. Nonetheless, if you did need to disable the default constructor, this would be achieved like this:
```cpp
class MyClass {
  public:
    MyClass () = delete;   // <- explicitly deleted default constructor

  ...
};
```

> [!TIP]
> the `= default` and `= delete` syntax can be used to force enable or disable the generation of other special methods that we are yet to encounter (copy & move constructors & assignment operators, destructors).


### Constructor delegation

In some cases, we may wish to provide constructors that somehow build on functionality provided by another constructor. This can be achieved using [constructor delegation](https://www.geeksforgeeks.org/cpp/constructor-delegation-c/), whereby one constructor invokes another constructor as part of its own execution.

An example might be a class to hold some data. The default constructor can be used to initialise our class to an empty state. Another constructor can be used to initialise our class to hold a vector of data, provided as an argument. This might look like this:
```cpp
class MyClass {
  public:
    MyClass () = default;   // <- OK since we can rely on the std::vector constructor
    MyClass (const std::vector<float>& data) : m_data (data) { }

    void set_data (const std::vector<float>& data) { m_data = data; }
    ...
  private:
    std::vector<float> m_data;
};
```
We might also have a function declared elsewhere to load data from file, for example:
```cpp
std::vector<float> load (const std::string& filename)
{
  std::ifstream in (filename);
  std::vector<float> data;
  float val;
  while (in >> val)
    data.push_back (val);
  return data;
}
```
We can provide another constructor for our class that accepts a *filename* as an argument, whose action would be to load the data from file and use that as the data in our class. We can then load the data using the `load()` function within the body of the constructor:
```cpp
    ...
    MyClass (const std::string& filename) { m_data = load (filename); }
    ...
```
Or better, within the *list initialiser*:
```cpp
    ...
    MyClass (const std::string& filename) : m_data (load (filename)) { }
    ...
```
Or better still, using *constructor delegation* or *constructor chaining*, relying on the *other* constructor that accepts a `std::vector<float>`:
```cpp
    ...
    MyClass (const std::string& filename) : MyClass (load (filename)) { }
    ...
```
In that last case, we use [constructor delegation](https://www.geeksforgeeks.org/cpp/constructor-delegation-c/) to have one constructor build on functionality provided by another constructor. When using this approach, the call to the other constructor must be the *only* entry in the list initialiser.

The above example means that we write simpler code at the point of use. To illustrate, this uses the default constructor only:
```cpp
MyClass obj;
auto data = load (filename);
obj.set_data (data));
```
This uses the first parameterised constructor:
```cpp
auto data = load (filename);
MyClass obj (data);
```

> [!NOTE]
> We could also write this as a one-liner:
> ```cpp
> MyClass obj (load (filename));
> ```

Finally, this uses the second parameterised constructor:
```cpp
MyClass obj (filename);
```
All three of the above code samples produce equivalent results, though the latter is the most concise and elegant, while remaining sufficiently expressive for others developers to immediately understand its intent. 

Bear in mind that the above example has deliberately been kept very simple to illustrate the principle. In practice, our class may have many other attributes that may need to be initialised appropriately &ndash; in such cases, the benefits of constructor delegation may be more evident, as the second constructor can rely on all the initialisation already performed by the first constructor, and does not need to duplicate any of these initialisations (this avoids code duplication, reducing the scope for subtle bugs if any of these initialisations are subsequently modified in one place but not the other, and so increases the maintainability of the code).

### Exercises

<br>

> ▶️ In a previous exercise, we had set up a simple class to hold student records. Add a default constructor to this class.
>
> **[Click here to access the initial project files](../tree/main/examples/4B/student_class)**
>
> *[🔍 check your answer](../tree/4B_student_default_constructor/examples/4B/student_class) (or check the [diff](../commit/4B_student_default_constructor))*

<br>

> ▶️ Add a parameterised constructor to your `Student` class, allowing the name, date of birth, and ID to be specified. The GPA should be initialised to zero.
>
> *[🔍 check your answer](../tree/4B_student_parameterised_constructor/examples/4B/student_class) (or check the [diff](../commit/4B_student_parameterised_constructor))*

<br>

> ▶️ Add an additional parameterised constructor to your `Student` class, which should allow the same attributes to be set as the existing one, but additionally allows the marks for the first module to be provided. These marks will be used to fill in the first entry in the module marks vector.
>
> *[🔍 check your answer](../tree/4B_student_parameterised_constructor2/examples/4B/student_class) (or check the [diff](../commit/4B_student_parameterised_constructor2))*

<br>

> ▶️ The university also needs to keep track of their student's visa status, which can be one of: home, international, or visitor. Add an attribute to represent the student's visa status to your `Student` class, and provide a method to access this information. Modify your parameterised constructors to accept an additional argument to specify the student's visa status, which should default to 'home'. 
>
> *[🔍 check your answer](../tree/4B_student_constructor_with_default_argument/examples/4B/student_class) (or check the [diff](../commit/4B_student_constructor_with_default_argument))*

<br>



## The copy constructor

There is a special type of constructor used when *instantiating* an object as a *copy* of another. For example, both of these examples invoke the [copy constructor]():
```cpp
MyClass obj;    // <- existing instance to be copied

MyClass obj2 = obj;    // these two cases are considered
Myclass obj3 (obj);    // to be strictly equivalent
```

This is distinct from assigning an object to another *after* it has already been instantiated:
```cpp
Myclass obj;
Myclass obj2;

obj2 = obj;    // <- uses the assignment operator - NOT the copy constructor!
```
The example above relies on the assigment operator, which we will cover shortly. This is because `obj2` has already been default-constructed by the time the assignment happens. 

> [!TIP]
> It can be confusing that this relies on the copy constructor:
> ```cpp
> MyClass obj2 = obj;
> ```
> while this relies on the default constructor followed by the assignment operator:
> ```cpp
> MyClass obj2;
> obj2 = obj;
> ```
> This is one of those cases where C++ can seem a bit idiosyncratic. The trick is to focus on whether the object is being instantiated within the same statement: if so, then the copy constructor will be used. If in separate statements (i.e. there is a semicolon between the declaration of the object and the `=` sign), then it will use the assignment operator.

The copy constructor is declared like any constructor, but accepts a single argument of the same type as our class &ndash; passed as a `const` reference:
```cpp
class MyClass {
  public:
    MyClass () = default;
    MyClass (float data, int number) : m_data (data), m_number (number) { }
    
    // copy constructor:
    MyClass (const MyClass& other)    // <- expects a single argument of type MyClass
      : m_data (other.m_data), m_number (other.m_number) { }

  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```

### Implicitly declared copy constructor

As for the default constructor, a default version of the copy constructor is implicitly created if none is explicitly provided. It performs the bare minimum expected actions: each attribute of the new object is copy-constructed from the matching attribute of the object being copied from, in the same order as declared in the class. 

In many cases, the default copy-constructor is sufficient for our needs, and performs exactly what we would have expected. This is true particularly when all the class attributes have well-defined copy constructors, which is the case for plain old data types (e.g. `float`, `int`, ...) and most standard classes (`std::string`, `std::vector`, ...). 

> [!NOTE]
> Sometimes, the compiler is not able to generate an implicit copy constructor. This can happen if for example any of our attributes don't themselves have a usable copy constructor. This won't generally cause any issues, *unless* we write code that happens to rely on the existence of a copy constructor.


#### Explicitly defaulted copy constructor

As was the case with the default constructor, we can explicitly request the creation of the default copy constructor if it does what we need it to. This makes our intention to rely on the default copy constructor more explicit. As before, this is achieved using the `= default` construct:

```cpp
class MyClass {
  public:
    MyClass () = default;   // <- explicitly defaulted default constructor
    MyClass (const MyClass& other) = default;   // <- explicitly defaulted copy constructor

    MyClass (float data, int number) : m_data (data), m_number (number) { }
    
  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```

Also as before, if required, we can disable the implicitly declared copy constructor using the `= delete` construct:
```cpp
class MyClass {
  public:
    MyClass () = default;   // <- explicitly defaulted default constructor
    MyClass (const MyClass& other) = delete;   // <- explicitly DELETED copy constructor
    ...
```
This can be useful in situations where we do not want to allow objects of this type to be copied &ndash; though you will not need to worry about this at this stage in your learning!

<br>

> ▶️ Create a new program, and declare a new class called `TestClass`. Your class should have two attributes: an `int` called `m_value` and a `std::string` called `m_label`. Add the following to your class:
> - a default constructor to initialised these values, and additionally print to terminal that the object has been created (along with the values it was initialised with);
> - a parameterised constructor to allow the user to provide these values, which will also print to terminal that the object has been created and the values it was set to;
> - a copy constructor, which will also print to terminal that the object has been copied, and the values that it is now set to;
>
> In your program's `main()` function, add statements to create objects of your class, constructed using these different constructors, and verify that these calls all work as expected.
>
> *[🔍 check your answer](../blob/4B_test_class_constructors/examples/4B/test_class/main.cpp)*

<br>

> [!NOTE]
> C++11 introduced the concept of [move semantics](https://www.geeksforgeeks.org/cpp/stdmove-in-utility-in-c-move-semantics-move-constructors-and-move-assignment-operators/), which allows for construction or assignment from another instance of the same class by *transferring ownership* of resources (memory, files, active connections, etc). This can significantly help with performance and memory usage by avoiding needless deep copies. 
>
> With the introduction of move semantics, classes were extended with additional [move constructors](https://www.geeksforgeeks.org/cpp/move-constructors-in-c-with-examples/) and [move assignment operators](https://www.geeksforgeeks.org/cpp/move-assignment-operator-in-cpp-11/). 
>
> As mentioned previously, move semantics are an advanced topic and beyond the scope of this introductory course. We only mention them here to alert readers to their existence, in case they encounter references to them from other sources. 


## The class destructor

In counterpart to the constructor, the destructor is invoked when an object is destroyed. This happens when it reaches the end of its *lifetime* &ndash; typically when it goes out of scope. For example:
```cpp
int main() 
{
  MyClass obj;   // <- obj is instantiated here
  ...
  
  if (something) {
    MyClass other_obj;   // <- another instance other_obj is created here
    ...
    // do something with it
    ...
  } // <- other_obj goes out of scope: MyClass destructor invoked here
  
  return 0; 
} // <- obj goes out of scope: MyClass destructor invoked here
```

The purpose of the destructor is perform any special actions or clean-up required when the object is destroyed. This can include:
- releasing any resources held by the object, including memory, file handles, open connections to other servers or databases, etc. 
- finalising any operations that may have been pending (e.g. waiting for the completion of some other job).
- logging the fact that the object has been destroyed and any resources it might have held have therefore been released (useful for debugging).

Declaring the destructor is done as follows:
```cpp
class MyClass {
  public:
    MyClass () = default;
    ...

    // destructor: 
    ~MyClass () { 
      // any clean-up or logging operations can be performed here
    }
}
```
Note that the destructor is named after the class itself, but with a leading tilde (`~`). It takes no arguments, and only one destructor can be defined. It is invoked immediately *before* the memory holding the object's attributes is released.

> [!NOTE]
> [The destructor should not throw exceptions](https://isocpp.org/wiki/faq/exceptions#dtors-shouldnt-throw), making it ill-suited to performing operations where runtime errors might be expected. The reason for this limitation is that the C++ language is unable to handle the case where a destructor throws *while another exception is being processed*. This can easily happen during stack unwinding: if an exception is thrown but not immediately caught, the function will be stopped and control will return to its parent function, causing local variables to be destroyed. If a destructor for one of the local variables throws at this point, the program will be terminated, as there is no way in C++ to handle two concurrent exceptions. 


### The implicitly declared destructor

As before, a destructor is implicitly created if one hasn't been explicitly declared in the class. Again, it performs the bare minimum actions expected: it will invoke the destructor for each of our class's attributes, one after the other &ndash; but this time in *reverse order* of their declaration in the class (this mirrors the actions performed in the constructor, which had constructed the attributes in order of their declaration).

In many cases, the implicitly declared destructor performs exactly the actions we need, and there is no need to write our own version. In such cases, we can simply omit it from our class, or if we wish to be more explicit, we can as before request the use of the defaulted destructor:
```cpp
class MyClass {
  public:
    MyClass () = default;   // <- explicitly defaulted default constructor
    MyClass (const MyClass& other) = default;   // <- explicitly defaulted copy constructor
    
    ~MyClass () = default;   // <- explicitly defaulted destructor 

    ...
};
```


At this stage of your learning, you will rarely (if ever) need to write your own destructors, especially when using plain old data types (`int`, `double`, ...) and standard classes with well-defined destructors (`std::string`, `std::vector`, ...). We will encounter cases that require explicit destructors much later on in the course.

> [!NOTE]
> Constructors and destructors are used to great effect in C++ to manage limited resources such as memory, files, internet connections, etc. The constructor allocates or otherwise acquires the resource, and the destructor releases it, which ensures that resources are always released as soon as they are no longer required, ready for use in other parts of our code, or by other programs.
>
> You will find this principle in action in many of the standard classes we have already been using: `std::string` & `std::vector` both manage their own memory regions to hold the corresponding data, requesting more memory when required, and releasing it when destroyed. Likewise, the `std::fstream` family of classes manage their own [file handle](https://www.geeksforgeeks.org/cpp/file-handling-c-classes/), and will close it in their destructor, ensuring the program does not run out of file handles (an otherwise limited resource). 
>
> This is such a common idiom in C++ that it has its own acronym: [RAII (Resource Acquisition is Initialisation)](https://www.geeksforgeeks.org/cpp/resource-acquisition-is-initialization/) &ndash; though the acronym itself is widely acknowledged to be a poor reflection of what it means. This is also known by other names: Constructor Acquires, Destructor Releases (CADRe), or Scope-based Resource Management (SBRM). However, RAII remains by far the most common name for this.

<br>

> ▶️ Modify your earlier `TestClass` example by adding a destructor, which will also print to terminal that the object is being destroyed, and the values that it had been set to.
>
> *[🔍 check your answer](../blob/4B_test_class_destructor/examples/4B/test_class/main.cpp) (or check the [diff](../commit/4B_test_class_destructor))*

<br>

> ▶️ One way to compute the value of *π* is to sample a square, and count how many samples fall within the circle as a proportion of the total number of samples. This provides an estimate of the ratio of the area of the unit circle (*π*) relative to the area of the square (4), allowing us to obtain an estimate of π as 4×(fraction in circle).
>
> ![unit circle in a square](assets/circle_in_square.png)
>
> A program has been written to estimate the value of π using this procedure. It contains a function that iterates over a grid on the unit square, and computes the number of (x,y) samples that fall within the circle (x²+y²<1). The function takes a single argument, corresponding to the number of grid samples along each axis (so a value a 1000 means there will be a total of 1000×1000 samples), and returns a floating-point value corresponding to the estimated fraction. 
>
> **[Click here to access the initial project files](../tree/main/examples/4B/progress_meter)**
>
> You will notice that the program can take some time to iterate over all the samples for large grid sizes, and can therefore appear to have stalled. To ensure users don't think the program has crashed, it is helpful to provide a *progress meter*.
>
> Add a class to your project, called `ProgressBar`, whose purpose is to provide the current progress status to the user, as a percentage of the task. The idea is to specify how many 'items' of work need to be processed when initialising the progress meter, and progressively increment the count of completed 'items' during processing. During the incremental update, the task completion is computed as a percentage and displayed on the terminal.
> - The class should have a single parameterised constructor, taking a text message to display while reporting the progress, and a maximum integer count, representing the total amount of work to be done in the task. 
> - The class should have a method called `inc()` whose job is to increment the amount of work done so far by one and update the progress report accordingly. This should compute the percentage completed so far (100 × current count divided by max count), and write an appropriately formatted update to `std::cerr`, which should look something like (assuming the text provided to the constructor was 'sampling unit circle'):
>   ```
>   [ 19%] sampling unit circle...
>   ```
>   To ensure updates don't keep flooding the terminal, the display should overwrite the previous message. This can be done by printing the *carriage return* special character (`\r`) as the first character (which brings the cursor to the start of the line), and not using a newline at the end to stay on the same line.
> - The class should have a destructor whose job is to print the final message, this time terminated with a newline character to ensure subsequent writes to the terminal start on the next line, as expected. This message could look something like:
>   ```
>   [done] sampling unit circle...
>   ```
>
> Use your new `ProgressBar` class in the `fraction_in_circle()` function, constructing an instance of your `ProgressBar` with suitable parameters, and invoking its `inc()` method at suitable intervals in the iterations. Compile and test your program with larger values of the grid size to verify its operation.
>
> *[🔍 check your answer](../tree/4B_progress_meter/examples/4B/progress_meter/) (or check the [diff](../commit/4B_progress_meter))*

<br>


## The copy assignment operator

While the copy constructor is invoked when instantiating a copy of an existing object, the assignment operator is used when copying the contents of an existing object into another existing object. The difference lies in whether the object being copied into is in the process of being instantiated, or whether it already exists. For example:
```cpp
MyClass original;
MyClass copy;

...

copy = original;   // <- the object 'copy' already exists: invokes the copy assignment operator
```
In constrast to the copy constructor, where all attributes are themselves in the process of being initialised, the copy assignment operator may need to dispose of its previous contents and perform any associated clean-up. For example, our class may hold some data that we had previously loaded, and we may need to discard these data before copying over the new data.

The copy assignment operator is declared using this special syntax (this is an example of [operator overloading](https://www.geeksforgeeks.org/cpp/operator-overloading-cpp/), which we will cover in more detail in subsequent sessions):
```cpp
class MyClass {
  public:
    MyClass () = default;   // <- explicitly defaulted default constructor
    MyClass (const MyClass& other) = default;   // <- explicitly defaulted copy constructor

    // the copy assignment operator:
    MyClass& operator= (const MyClass& other) {
      m_data = other.m_data;      // <- manually copy required attributes 
      m_number = other.m_number;  // <- from original 
      return *this;     // <- return a reference to the current instance 
    }

    ~MyClass () = default;   // <- explicitly defaulted destructor 

    MyClass (float data, int number) : m_data (data), m_number (number) { }
    
  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```
There are a few things to note here:
- the name of the copy assignment operator is `operator=`, which is a special form used for [operator overloading]((5A)-Operator-overloading). 
- it normally returns a non-const reference to the same object it was invoked on. This allows its use in more complex constructs, such as:
  ```cpp
  MyClass original;
  ...
  MyClass obj;
  ...
  MyClass obj2;
  
  // copy original to obj, then copy the result (obj) to obj2:
  obj2 = obj = original;
  ```
- To return a reference to the current instance, we use the [this pointer](#the-this-pointer-referring-to-the-current-instance). This is a special variable which is implicitly defined for each class, and contains the current object's own memory location. We can return what this pointer is currently pointing to (the current instance of this class) using the [dereference operator](https://www.geeksforgeeks.org/cpp/cpp-dereferencing/) as `*this`. We will cover this in more detail in subsequent sessions.
- the copy assignment operator expects a single argument, of the same class type. This should be provided as a `const` reference. 
- the body of the copy assignment operator needs to copy over the relevant contents, which in many cases simply involves a straight copy onto the current attributes. If any clean-up actions are required, they should be performed before these assignments, when the attributes still contain the information pertaining to the previous contents.


### The implicitly declared copy assignment operator

As was the case for the default and copy constructors, and the destructor, if no copy assignment operator is explicitly provided, a default version will implicitly be created. Again, this performs the bare minimum operations expected: it will take each attribute in turn, and invoke that attribute's own copy assignment operator to copy over the matching attribute from the object being copied from, in the order declared in the class. In many cases, this is exactly what we need, particularly when using plain old data types or standard classes with well-defined copy assignment operators. And as before, we can if we wish or need to, explicitly request the creation of the explicitly defaulted copy assignment operator:
```cpp
class MyClass {
  public:
    MyClass () = default;   // <- explicitly defaulted default constructor
    MyClass (const MyClass& other) = default;   // <- explicitly defaulted copy constructor

    // explicitly defaulted copy assignment operator:
    MyClass& operator= (const MyClass& other) = default;

    ~MyClass () = default;   // <- explicitly defaulted destructor 
    ...
```

<br>

> ▶️ Modify your earlier `TestClass` example by adding a copy assignment operator, which will also print to terminal that the object is being copied, reporting the values that it has now been set to.
>
> *[🔍 check your answer](../blob/4B_test_class_copy_assignment/examples/4B/test_class/main.cpp) (or check the [diff](../commit/4B_test_class_copy_assignment))*

<br>


> [!NOTE]
> **The rule of five**
>
> On this introductory course, you are unlikely to need to declare your own copy constructors, destructors or assignment operators. However, you will often find that if any one of them needs to be declared, they *all* need to be declared. This is because if any of them *needs* to be defined, this is normally because the class is managing some resource that requires special handling &ndash; and if it needs special handling in e.g. the destructor, it will almost always require special handling in the copy constructor and copy assignment operator. 
>
> This is known as [the rule of Five](https://www.geeksforgeeks.org/cpp/rule-of-five-in-cpp/), because there are five methods that should *all* be declared if any one of them needs to be defined:
> - copy constructor
> - copy assignment operator
> - destructor
> - *move constructor (not covered on this course)*
> - *move assignment operator (not covered on this course)*
>
> On this course, you should not need to write your own versions of any of these methods &ndash; as long as you rely on well-defined standard types!


# How to split a class over multiple files

So far, we have only seen examples of these special methods defined inline, within the class declaration. While this is perfectly legal, it is often preferable to define these methods separately, in the corresponding `cpp` file. This is particularly true for larger classes, where the amount of work that needs to be done is large enough to warrant being compiled separately.

We have already seen [how regular methods can be defined separately]((4A)-User-defined-data-types:-struct,-enum,-type-aliases#defining-methods-outside-the-class-declaration). This can also be done for the constructors, copy assignment operator, and destructor. To illustrate, consider this example, where everything is currently declared inline:
```cpp
class MyClass {
  public:
    MyClass () :  // <- default constructor
        m_data (0.0), 
        m_number (0) 
        { }

    MyClass (const MyClass& other) :  // <- copy constructor
        m_data (other.m_data),
        m_number (other.m_number) 
        { }

    MyClass (float data, int number) :  // <- parameterised constructor
        m_data (data), 
        m_number (number) 
        { }

    MyClass& operator= (const MyClass& other) {  // <- copy assignment operator
      m_data = other.m_data;
      m_number = other.m_number;
      return *this;
    }

    ~MyClass () {  // <- destructor
      std::cerr << "destroying instance\n";
    }

    void  set_data (float data) { m_data = data; }
    float get_data () const { return m_data; }
    
  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```

We can split this class into the main declaration, which would be located in a suitably-named header file, e.g. `myclass.h`:

**`myclass.h`**:
```cpp
class MyClass {
  public:
    MyClass ();
    MyClass (const MyClass& other);
    MyClass (float data, int number);
    MyClass& operator= (const MyClass& other);
    ~MyClass ();

    void  set_data (float data) { m_data = data; }
    float get_data () const { return m_data; }
    
  private:
    float m_data = 0.0;
    int   m_number = 0;
};
```

with the method definitions in a matching `cpp` file, named to match:

**`myclass.cpp`**:
```cpp
#include "myclass.h"

MyClass::MyClass () : 
        m_data (0.0), 
        m_number (0) 
{ }

MyClass::MyClass (const MyClass& other) : 
        m_data (other.m_data),
        m_number (other.m_number) 
{ }

MyClass::MyClass (float data, int number) : 
        m_data (data), 
        m_number (number) 
{ }

MyClass& MyClass::operator= (const MyClass& other) 
{
  m_data = other.m_data;
  m_number = other.m_number;
  return *this;
}

MyClass::~MyClass () {
  std::cerr << "destroying instance\n";
}
```

This is almost exactly the same as we saw for regular methods, though with some key differences. 
- Constructors and destructors have no return type (not even `void`), and this is reflected in their definitions
- Like regular member functions, the full name of each special method resides within the scope of its parent class: `MyClass` in this case. This means all methods have the prefix `MyClass::` (this can look quite odd for constructors, which have the full name `MyClass::MyClass()`...).


<br>

> ▶️ Modify your earlier Student class to define all constructors in the `student.cpp` file. 
>
> *[🔍 check your answer](../tree/4B_student_separate_definition/examples/4B/student_class/) (or check the [diff](../commit/4B_student_separate_definition))*

<br>



# The `this` pointer: referring to the current instance

[The `this` pointer](https://www.geeksforgeeks.org/cpp/this-pointer-in-c/) is a keyword that acts as an implicit pointer available within all regular member functions of a class. It always points to the specific object (instance) for which the function is being called. For example, consider the following class:
```cpp
class Fraction {
  public:
    Fraction () = default;
    Fraction (const Fraction& orig) = default;
    Fraction (int numerator, int denominator) : m_num (numerator), m_denom (denominator) { }
    
    // increment fraction by one:
    Fraction& increment () { 
      m_num += m_denom;
      return *this;          // <- return current instance of the class
    }

    // display fraction on terminal:
    void print () const {
      std::cout << "fraction " << m_num << "/" << m_denom << "\n";
    }

  private:
    int m_num = 0;
    int m_denom = 0;
};
```
In the above example, the `increment()` function modifies the class attributes and returns the current instance by dereferencing the `this` pointer. To understand what this means, let's see how this works out when in use:
```cpp
Fraction f (1, 3);        // <- instantiate a new fraction with the content 1/3
f.increment();            // <- increment fraction, new value is 4/3
```
In the example above, the `increment()` method is invoked on the object `f`. Therefore, when executing the code in the `increment()` method, the `this` pointer will contain the memory location (address) of `f`, and `*this` therefore refers to `f` itself. 

This is often used to differentiate between class members and arguments that may have the same name &ndash; or simply to make it very explicit that we are referring to a class member. For example, consider this additional method for the class above:
```cpp
class Fraction {
  public:
    ...
    
    // increment fraction by one:
    Fraction& add_to_numerator (int m_num) { 
      this->m_num += m_num;  // <- makes it clear which is the class member, and which the argument
      return *this;
    }

  private:
    int m_num = 0;
    int m_denom = 0;
};
```

> [!TIP]
> Some projects will expect members to be *always* be prefixed with `this->` as part of their [coding guidelines](https://www.geeksforgeeks.org/software-engineering/coding-standards-and-guidelines/), as this makes the intent very clear: `this->data` is a class member, while `data` on its own might not be. However, it does not remove all ambiguities: `this->data` must indeed refer to a class member, but there is no guarantee that a simple `data` on its own is *not* a class member. 
>
> To avoid confusion between which variables are class members and which are not, most projects rely on *naming conventions* instead, such as the one recommended on this course: the `m_` prefix signals that the variable is a class member. This avoids most sources of confusion, since it is trivial to ensure arguments passed to methods do not have the `m_` prefix. With this convention, the above example would simply be written as:
> ```cpp
>   // increment fraction by one:
>    Fraction& add_to_numerator (int numerator) { 
>      m_num += numerator;  // <- it's clear which is the class member, and which the argument!
>      return *this;
>    }
> ```

A more compelling use for the `this` pointer is the ability to return a reference to the same instance as the method was originally called on. This can be used for method chaining, for example:
```cpp
Fraction f (1, 3);        // <- instantiate a new fraction with the content 1/3
f.increment().print();    // <- method chaining: we can invoke more methods on return value of increment()!
```
In the example above, the `increment()` method returns the same instance it was invoked on: `f`. This means we can call further methods on it, such as the `print()` method. This can be used to good effect to design expressive interfaces to our classes &ndash; a technique known as a [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface). In fact, you have already used an example of such an interface when using [the `terminal_graphics` library]((3B)-Multi-file-projects#the-terminal_graphics-library). 

<br>

> ▶️ The [Lorenz attractor](https://en.wikipedia.org/wiki/Lorenz_system) is a well-known system of 3 ordinary differential equations that exhibit chaotic behaviour. The path of a 3D point is driven by the following equations:
>
> $$ \frac{dx}{dt} = \sigma (y-x) $$
> $$ \frac{dy}{dt} = x (\rho-z)-y $$
> $$ \frac{dz}{dt} = xy - \beta z $$
>
> where $\sigma$, $\rho$ and $\beta$ are parameters typically set to the values 10, 28 and 8/3 respectively.
>
> This can be simulated by using a predefined small time step $\delta t$, and computing the next position based on the computed velocities computed above:
>
> $$x_{n+1} = x_n + \delta t \times \frac{dx}{dt} $$
> $$y_{n+1} = y_n + \delta t \times \frac{dy}{dt} $$
> $$z_{n+1} = z_n + \delta t \times \frac{dz}{dt} $$
>
> Write a class to simulate the Lorenz Attractor. Your class should have private attributes to hold all the parameters ($\sigma$, $\rho$, $\beta$, $\delta t$ and the initial position), and methods to:
> - set the initial {x,y,z} position
> - set the 3 parameters $\sigma$, $\rho$ and $\beta$
> - set the time interval $\delta t$
> - run the simulation for the number of time steps specified as an argument, recording and returning the {x,y,z} positions at each time step in a suitable data structure.
>
> Your methods (other than the final simulate method) should return a reference to their object (using the `this` pointer), to allow these methods to be called on the output of another methods, thereby providing a [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface).
>
> Make use of your class in your `main()` function, and plot the positions as a 2D plot as a projection in the x-z plane using the terminal graphics library. Your plot should look like this:
> 
> ![Lorenz attractor](assets/lorenz_attractor.png)
>
> *[🔍 check your answer](../blob/4B_lorenz_attractor/examples/4B/lorenz_attractor/main.cpp)*

<br>



# Object-Oriented Programming

Now that you have a basic understanding of classes and objects, we can turn our attention to the broader concept of object-oriented programming (OOP) and how to design effective programs with this [programming paradigm](https://www.geeksforgeeks.org/system-design/introduction-of-programming-paradigms/). 

## OOP core principles

Object-Oriented Programming is based on [4 core principles](https://khalilstemmler.com/articles/object-oriented/programming/4-principles/):
- abstraction
- encapsulation
- polymorphism
- inheritance

We have already encountered two of them, and some of the third. There is still a lot more to cover, but it's worth describing these principles at this stage to give us a clearer idea of how to design our classes. 

## Abstraction

Abstraction aims to provide a simplified interface to otherwise complex systems. This allows us to focus on how to *use* these abstractions to solve problems, without worrying about the details of *how* these abstractions are implemented.

We use abstractions all the time:
- cars provides a uniform and familiar interface to the driver, regardless of the type of engine, gearbox, etc. 
- TVs can be operated by remote control, without the need to understand whether this is a plasma or LCD screen, whether the signal comes over the air, via cable, or the internet, etc. 
- a coffee machine can be operated by providing water and coffee beans, then pushing the right button, without needing to worry about the temperature and pressure of the water, the coarseness of the grind, etc.

These are all examples of *abstraction*.

### How is this implemented in C++?

Abstraction can be achieved in C++ by providing *intuitive interfaces* to potentially complex objects.  The most common manifestation is the use of *classes* with *methods*.

For example:
- In our `compute_mean` project, we crated a `PatientData` class to represent the data for a single patient.
  - this provides a more intuitive way to interact with the data for each individual patient 
- Our `Student` class provides an interface to interact with the information for each student.

While classes are the most obvious form of abstraction in C++, bear in mind that regular functions also provide a level of abstraction. For example, our `load_patient_data()` function allows us to load the data from the file containing the patient data, without needing to worry about how the data are stored within the file. 


## Encapsulation

Encapsulation refers to two distinct (though related) concepts, and can therefore be difficult to pin down. It can refer to the principle of bundling data and methods to operate on that data into a single unit (the class) &ndash; this is very strongly related to the concept of *abstraction*. Alternatively (and perhaps more importantly), encapsulation can also refer to the concept of [data hiding](https://en.wikipedia.org/wiki/Data_encapsulation) to protect the internals of the implementation from unauthorized access.

Encapsulation therefore aims to maintain the integrity of a system, by protecting its internal components and preventing direct manipulation other than through the interface provided. This allows us to use complex objects without worrying about causing accidental damage, because our classes have (hopefully) been designed to remain self-consistent and safe when used as intended.

Again, there are plenty of everyday examples of encapsulation:
- Many electrical devices use non-standard, sometimes hidden screws to prevent users from trying to 'fix' their device.
- Modern smartphones are locked down to prevent malicious or accidental damage to the operating system.
- Trying to open up your laptop will most likely void your warranty!

All of these are examples of encapsulation: they aim to ensure the integrity of an object or system.

### How is this implemented in C++?

Encapsulation can be achieved in C++ by protecting the internal *state* of objects. The most common way is to use classes, storing the *state* of the object as private attributes, along with suitably designed public methods to interact with these attributes safely. These methods need to provide the abstraction (the public interface), but also to ensure the integrity of the data in the class.

For example, consider our `Student` class, which included the grade-point average as an attribute. However, the numerical value of the GPA depends on the individual scores obtained for each module and their relative weightings. It should not be possible to modify the GPA without making the corresponding changes to the module scores, or vice-versa, otherwise the information stored in the object will become inconsistent. This can be achieved by providing methods to modify the individual module scores and/or weightings, which are then responsible for updating the GPA as required, while only providing a method to *query* the GPA. 


## Inheritance

Inheritance allows one class to derive from and extent another class, allowing strongly related objects to share common attributes and methods. This allows for code re-use, simplifying the implementation and maintenance of shared functionality. It can also be used to implement multiple sub-types that share a common set of features.

Examples of inheritance include:
- cars that share a common chassis and engine, but can be customised with different bodywork, furnishings, and extras: e.g. Volkswagen Golf, Audi A3, and Skoda Octavia.
- laptops are often designed as a series, with a range of models sharing common attributes (chassis, screen, battery, etc), but different CPUs, memory, storage, etc. 

These are examples of making use of a common base, which can then be extended in different ways for specific products. This allows developers to optimise a single shared base, and spend more time on the features specific to each product.
 
### How is this implemented in C++?

Inheritance in achieved in OOP by allowing a *base class* to be inherited by one or more *derived classes*. The data members of the base class are also present in any derived class. The derived class *is* a realisation of the base class, but also *extends* the base class by adding more data members, methods, or providing their own implementation of some of the methods in the base class &ndash; this forms the basis of [runtime polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) in C++ (see below).

We will cover inheritance in more detail later on in this course. 


## Polymorphism

The word 'polymorphism' comes from Greek, and means 'many forms'. [Polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) refers to the ability to define different objects that provide the *same interface*. It allows us to focus on *using* the object, rather than worrying about *how* it works.

There are many day-to-day examples of polymorphism:
- Cars all have a steering wheel and pedals, even though what these do may be implemented completely differently for different types of car.
- Bank accounts all have one or more account holders, balance, history of previous transactions, etc., but come in different variants: current, savings, investment, mortgage, ...
- Many numerical problems can be represented as a *cost function*, which computes a *cost* for a given set of input parameters. Solving these problems can be done by optimisation: finding the set of parameters that minimises the value of the cost function. There are many types of optimisation algorithm that can be applied to a wide variety of problems &ndash; even though the internal calculations of the cost function may be completely different, and will not be known to the optimisation algorithm.

These all involve objects with a known, common *interface*, but different *implementations*.

### How is this implemented in C++?

C++ supports different types of polymorphism:

#### Compile-time or *static* polymorphism

In this form, a common interface is defined in the (human-readable) C++ code, and the compiler deduces which implementation to use when generating the binary code. C++ provides two main ways to achieve compile-time polymorphism:

- **[Function overloading](https://www.geeksforgeeks.org/function-overloading-c/)**: we can provide multiple functions with the same name, but different arguments. The compiler will then use the appropriate version by [overload resolution](https://www.learncpp.com/cpp-tutorial/function-overload-resolution-and-ambiguous-matches/):
  ```cpp
  void display (int x)                { std::cout << x << "\n"; }
  void display (double d)             { std::cout << d << "\n"; }
  void display (const std::string& s) { std::cout << s << "\n"; }
  
  ...
  double val = 10.2;
  display (val);    // <- the compiler can deduce which version to invoke here
  
  ...
  std::string mesg = "not good!";
  display (mesg);   // <- the compiler can deduce which different version to use here
  ```

- **[Template functions](https://www.learncpp.com/cpp-tutorial/function-templates/) and [template classes](https://www.learncpp.com/cpp-tutorial/template-classes/)**: we will cover these in the next half of the course. 

  > Briefly, C++ templates provide the machinery for [generic programming](https://en.wikipedia.org/wiki/Generic_programming): we can define a function or class to operate on or contain one or more *generic* types. When the developers wants to use that function or class, the compiler works out what each of the *generic types* are (either from the context, or as specified explicitly), at which point the code for that specific realisation of the function or class can be produced.

#### Run-time or *dynamic* polymorphism

[Runtime polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) is useful when the system needs to interact with a generic type of object, but the specific type cannot be known at runtime, or may change at runtime. 

As an analogy, consider this simple interface:

![music player buttons](assets/music_buttons.png)

Hopefully, you can all recognise this as the interface you would expect to see on any music player. We can think of this as the *interface* that any music player must implement. We can then define more specific types of music players (e.g. CD, MP3, online streaming, etc.), each of which must provide the same *interface*, but also the specific *implementation* for what each button actually does. In this example, the *base* describes the expected interface, without necessarily providing any specific implementation for what the buttons actually do. Then, for any specific type of music player, *derived* classes can *inherit* from the *base* class and *override* the relevant methods, providing concrete implementations for each of these buttons. 

As another example, we may need to design a control system for a robotic arm, which consists of modular components that can be connected together in different configurations. We might have parts for rotating cuffs, elbow joints, straight connectors, pincers or cutting tips, etc. The control systems needs to adapt to the specific configuration that the operator might have decided to use that day. We do not know which parts are going to be used, or how they are connected to each other: only that we have modular components that plug one into the next.

In OOP, this problem would be addressed by defining a generic *base* class to represent a component, including its *public interface*. Each individual component would then *derive* from that *base* class and provide a concrete *implementation* for that interface. 

We will cover this in more detail in later sessions. 



## Relationships between objects

A fundamental aspect of OOP design is to break up a problem into distinct *objects*, and identify the *relationships* between these objects. The first challenge is to identify which aspects of the problem should be represented as distinct classes. The general rule is that each class should have a clear, distinct role or *responsibility* (this is also known as the [single responsibility principle](https://www.geeksforgeeks.org/single-responsibility-in-solid-design-principle/)). However, these are relatively abstract guidelines &ndash; in practice, it takes time and experience to develop a good instinct for how problems can be represented as objects.

The next challenge is to specify how these classes and objects are expected to interact with each other. There are different types of relationships in OOP, including notably:
- dependency
- association
  - aggregation
  - composition
- inheritance


## Dependency

Dependency is the most 'loose' form of relationship. Objects may 'know' about each other, but are otherwise independent. It may be used to represent "uses-a" relationships.

![dependency UML](assets/dependency.png)

For example, a class to load and store a matrix of data would depend on the `std::string` and the `std::ifstream` classes: `std::string` is used to provide the filename, while `std::ifstream` might be used internally in the class' `load()` method. 

More generally, classes `A` & `B` can be said to be in a *dependency* relationship if class `A` is only used in class `B`'s method(s) (whether as arguments or local variables), but not in a more persistent manner.

## Association: aggregation

Aggregation implies a weak association between two classes. This applies in situations where one class holds a reference to another, but does not otherwise 'own' it. It is said to represent "has-a" relationships

![aggregation UML](assets/aggregation.png) 

For example, a student has-a university, and vice-versa, but neither 'own' each other. This can be considered from the point of view of *lifetime*: closing down the university will not automatically terminate the student (or vice-versa). It is also possible for the student to drop out of university, or change to a different university

More examples of aggregation:

- `Company` has-a `Employee` (in fact, has-many `Employee`s): `Employee`s exist even if `Company` closes, and an `Employee` can be employed in multiple `Company`s.
- `Airplane` has-a `Passenger` (again, has-many `Passenger`s): decommissioning `Airplane` does not imply `Passenger`s need to be terminated. Here, a `Passenger` can only be on one `Airplane` at a time
- `Computer` has-a `Keyboard`: a `Computer` can exist without a `keyboard`, and a `Keyboard` can be removed, replaced, etc.

Aggregation can be unidirectional or bidirectional:
- a `Company` has-a `Employee`, but it's also possible that an `Employee` has-a `Company`.
- a `Computer` has-a `Keyboard`, but it would be odd to say that the `Keyboard` has-a `Computer`.

## Association: composition

Composition implies a stronger association between two classes. This applies in situations where one class is made up of other objects, including the other class under consideration. It can be said to represent "is-made-of" relationships.

![composition UML](assets/composition.png)

For example, a car is-made-of a chassis, engine, 4 wheels, etc.

Composition implies *ownership*: one object *contains* and manages the other. It also implies the *lifetime* of the *contained* object is tied to that of the *container* object.

Composition can only be unidirectional: the *container* object is responsible for the *contained* object. Furthermore, the *contained* object will (typically) have no 'knowledge' of or reference to its *container*.

More examples of composition:

- a `Building` is-made-of (multiple) `Rooms`: `Room` cannot exist outside of a `Building`.
- a `Book` is-made-of (many) `Pages`: here, relationship is one of lifetime: if `Book` is destroyed, so are its `Pages`.
- `Car` is-made-of `Motor` (amongst other parts!). This is a more contentious example, depending on context. A `Motor` can be taken out of a `Car`, replaced, etc. But a `Car` is not complete without a `Motor`, and the `Motor` is (usually!) destroyed if the `Car` is destroyed. Using composition in this case reflects the intention of the designer: a `Car` shall be made-of a `Motor`.


## Inheritance

Inheritance (also known as *generalisation*) is the strongest form of relationship. This applies in situations where one class is a specialisation of another, more general class. It can be said to represent "is-a" relationships.

![inheritance UML](assets/vertical-hierarchy-light.png)

Example of inheritance include:

- a computer screen is-a general type of display, and the computer will need to know how to interact with it in a generic way. But actual computer screens may use different technologies (LCD, LED, plasma, CRT, ...), and/or use different connectors (VGA, DisplayPort, HDMI, Thunderbolt, ...), and/or provide different native resolutions and refresh rates, etc. 
- `Dog` is-a `Animal`, and so is `Cat`, `Mouse`, `Pangolin`, ...
- `4WheelDrive` is-a `Car`, and so is `FrontWheelDrive`, `RearWheelDrive`, `Formula1`, ...
- `BluetoothMouse` is-a `Mouse`, and so is `USBMouse`, `PS/2Mouse`, `TouchPad`, `TouchScreen`, ...

We will see more example of inheritance when we cover this in later sessions.

## OOP design 

Object-Oriented Design (OOD) is the process of planning and designing software by conceptualizing it as a group of interacting *objects*, each representing an instance of a *class*.

These objects encapsulate both data and behaviour. In this context, the set of *data* held by an object can also be referred to collectively as the object's *state*, and is embodied in the object's *attributes* (aka *member variables*). Likewise, *behaviour* will also be referred to as the object's *interface*, and is typically embodied in the object's *methods* (aka *member functions*).

The aim of Object-Oriented Design is to create a system with the following properties:
- **Modularity**: Breaks down complex problems into manageable pieces.
- **Reusability**: Promotes reuse of existing components.
- **Scalability**: Makes it easier to extend and scale software.
- **Maintainability**: Enhances code readability and maintainability.

The OOP design process involves:
- Understanding the project brief and figuring out all the requirements
- mapping out *classes* that best represent the different components of the problem
- working out the *relationships* between these different classes
- writing out code that matches the design

When mapping out the different classes and objects, we need to consider:
- What is the purpose or responsibility of each class and/or object?
  - Ideally, each class should have a single, well-defined responsibility (this is the [single responsibility principle](https://www.geeksforgeeks.org/system-design/single-responsibility-in-solid-design-principle/))
- what data will each class need to encapsulate?
- What methods or behaviours will each class provide?
  - In other words, what *interface* or *abstraction* will it provide?
- What are the relationships between the different classes?


### Exercises

For all the exercises below, your solutions should include:
- a list of the different classes and/or objects in your design
- the distinct role of each class or object
- the relationships between your classes and/or objects
- a list of the essential attributes and methods for each class


<br> 

> ▶️ We need to design a program to read patient data from a local database, select patients based on user-specified criteria, and produce a PDF report suitable for viewing. 
>
> When designing the program, there are additional issues to consider:
> - Due to strategic decisions outside our control, we may need to switch to a different types of databases in future.
> - The format of the report may be a PDF for now, but we may wish to switch to HTML, Excel, or some other format in future.
> - Initially, our program will allow simple queries to be run to select patients, based on current requirements - but these requirements are likely to grow over time. 
>
> Suggest a suitable OOP design that would be appropriate for this program. 
> 
> *[🔍 check your answer](../blob/4B_OOP_design/examples/4B/patient_database.md)*

<br>

> ▶️ We need to design software to process and display electroencephalogram (EEG) data. EEG data consist of 21 simultaneous recordings of the electrical activity measured using electrodes placed at standard layout on the scalp, with a sampling rate of 250 Hz. However, the number of electrodes can go up to 256 on high-density EEG systems, and the sampling rate can also be higher on high-end systems. 
> 
> Electrical activity is typically displayed as a *montage*, consisting of a standard arrangement of electrode pairs, which involves showing the potential difference between known pairs of electrodes. This is illustrated in the figure below. 
>
> ![EEG montage](assets/eeg_montage.png)<br>
> [*Image from Westover et al., Neurocritical Care 33: 479–490 (2020)*](https://doi.org/10.1007/s12028-019-00911-4)
>
> There are many different types of these montages in common use, and our system needs to be able to handle any such scheme, which means computing the expected signal differences and displaying them accordingly. 
> 
> Our system also need to be able to process each signal using our standard noise reduction algorithm.
> 
> When designing the program, there are additional issues to consider:
> - The data are being recorded directly from the EEG recording system, using the appropriate hardware interface, but it is likely that we may need to modify the software to handle other systems in the future.
> - Our noise reduction algorithm may be modified or replaced in the future.
> - Our system should be capable of handling all standard and any future montages.
>
> Suggest a suitable OOP design that would be appropriate for this program. 
> 
> *[🔍 check your answer](../blob/4B_OOP_design/examples/4B/eeg_montage.md)*




<br>
