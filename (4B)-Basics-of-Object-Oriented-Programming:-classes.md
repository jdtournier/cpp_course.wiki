In the previous section, we introduced the concept of *classes*. These are the defining feature of *Object-Oriented Programming*, and are a core part of many programming languages (C++, C#, Java, Python, Ruby, TypeScript, Kotlin, Swift, R, and even Matlab). They provide a *framework* that allows us to arrange our code into relatively independent, but interacting *objects* to represent the different components of our program.

In this session, we will cover classes in more detail, and go over some fundamentals principles of Object-Oriented Programming.


# Classes in mode detail

The concept of classes and objects can seem very abstract at first. To make effective use of classes (and hence OOP), it is important to get a sense of what types of components they can represent, and how these components can be combined to solve more complex problems.

A class is a blueprint for one of our components.
  - Analogy: The class is the cookie cutter, and the objects are the cookies.

- An object is an instance of a class
- Class are made up of data and methods. 
- Access specifiers control access to public interface and private implementation details.


## Defining and Using Classes (recap)

- Class Definition: Syntax for defining a class (using the class keyword).
  - Members: Defining Data Members (attributes) and Member Functions (methods/behavior).
  - Creating Objects: Declaring variables (instances) of a class type.
  - Accessing Members: Using the dot operator (.) and arrow operator (->) with objects and object pointers.

- Access Specifiers:
  - `public`: Members are accessible from outside the class.
  - `private`: Members are only accessible from within the class (the mechanism for data hiding).
  - `protected` (Brief mention, covered fully with Inheritance).

## Methods, getters and setters (recap)

- Accessor Functions (Getters): Public methods used to safely retrieve the values of private data members.

- Mutator Functions (Setters): Public methods used to safely modify the values of private data members, often including validation logic.

- The `const` Keyword: Using `const` to mark member functions that do not modify the object's state, improving safety and flexibility.


## The class constructor

- Constructors:
  - Special member functions called automatically when an object is created.
  - Purpose: Initialize the object's data members.
  - Default Constructor: A constructor that takes no arguments.
  - Parameterized Constructor: Constructors that take arguments to initialize data.
  - The Initialization List: Using the member initializer list for efficient and explicit member initialization.

<br>

> ▶️ Example of default constructor

<br>

> ▶️ Example of constructor with argument(s)

<br>

> ▶️ Example of constructor with default argument(s)

<br>

> ▶️ Example of constructor overloading

<br>

The compiler will automatically generate a default constructor when none has been specified. This 'default' default constructor will invoke the default constructor for each of our data members. If our class contains other `class` or `struct` data members, their own constructor should perform some sensible initialisation, and our class's default constructor should behave as expected. However, plain old data types (`int`, `float`, etc.) have *trivial* constructors that perform no action, leaving their values uninitialised &ndash; it is not a good idea to have uninitialised values anywhere! In any case, you can often rely on this default constructor that is provided by default, unless you need to explicitly initialise certain members to different default values.

- Use of `= default` to explicitly insert a default constructor when it would otherwise be omitted (because another non-default constructor has been provided). https://www.geeksforgeeks.org/cpp/explicitly-defaulted-deleted-functions-c-11/
- Use of `= delete` to explicitly prevent the default constructor from being automatically added by the compiler. 


### Constructor delegation

Where one constructor can invoke one of our class's *other* constructors: https://www.geeksforgeeks.org/cpp/constructor-delegation-c/


## Copy constructor and assignment operator

- What they are, and when they are invoked

<br>

> ▶️ Example with multiple constructors, including copy constructor, and assignment operator with logging calls in each of them. The get students to write simple statements in `main()` to see what gets called and in what order. 

<br>

> [!TIP]
> If you only use well-behaved standard types, it is rarely necessary to explicitly write the copy constructor or copy assignment operator: the default action will typically behave as expected. For this reason, you are strongly encouraged use standard STL containers where possible. 
>
> We will illustrate some of the situations where these are required later on in the course.


- can also use `= default` or `= delete` for copy constructors and copy assignment operators too. Can be useful to ensure a class cannot be copied, for example. 


> [!NOTE]
> C++11 introduced the concept of [move semantics](https://www.geeksforgeeks.org/cpp/stdmove-in-utility-in-c-move-semantics-move-constructors-and-move-assignment-operators/), which allows for construction or assignment from another instance of the same class by *transferring ownership* of resources (memory, files, active connections, etc). This can significantly help with performance and memory usage by avoiding needless copies. 
>
> With the introduction of move semantics, classes were extended with additional [move constructors](https://www.geeksforgeeks.org/cpp/move-constructors-in-c-with-examples/) and a [move assignment operators](https://www.geeksforgeeks.org/cpp/move-assignment-operator-in-cpp-11/). 


## The class destructor

- Destructors:
  - Special member functions called automatically when an object is destroyed (goes out of scope).
  - Purpose: Clean up any resources acquired by the object (e.g., memory, files).
  - Introduce concept of RAII (Resource Acquisition Is Initialisation)

<br>

> ▶️ Example of destructor to log class destruction

<br>

> ▶️ Example of destructor to manage DB connection (or similar)

<br>

> ▶️ Example of destructor to flush buffer to file or finalise some operation in destructor

<br>


- Rule of Zero/Three/Five (Brief Note): A gentle introduction to the idea that if you define a destructor, you often need to define copy/move operations.

Emphasize that destructor and/or copy operations rarely need to be defined if you use well-defined types, including the C++ standard types. Only an issue when holding pointers / references, or other manually managed resources.

# How to split a class over multiple files

- Declaration in header, method definitions in `cpp`
- Like regular functions, but watch out for the more complex naming scheme, using the scope resolution operator: `Class::method ()`.

- Implementation in Multiple Files: Reinforcing the previous topic by implementing class declarations in a header file (.h) and definitions in a source file (.cpp).


# The `this` pointer: referring to the current instance

- The `this` Pointer: Understanding the implicit pointer to the current object within a member function, particularly useful in chained method calls.

<br>

> ▶️ Example of using `this->` to disambiguate between method arguments and data members that might have the same name. 
>
> Noting that this shouldn't be necessary if adhering to a naming convention where data members are clearly named differently (e.g. using the `m_` prefix as advocated on this course).

<br>

> ▶️ Example of returning `*this` to allow [method chaining](https://en.wikipedia.org/wiki/Method_chaining), which allows designs such as a [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface).
>
> Ideally include the `terminal_graphics` library in this example, given that this is precisely how it works.

<br>



- TBD: Not sure we should mention this at all... 
  Pointers to Objects: Declaring and using pointers to class objects, and the relationship between the `.` and `->` operators.


# OOP core principles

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

TODO: Example, the `PatientData` class that we set up for our `compute_mean` project:
- this provides an intuitive way to access individual pixels by providing their coordinates
- even though the pixels are stored in a one-dimensional `std::vector` internally

TODO: The `Student` class. Various segments in the robot arm projects also provide a level of abstraction
- the `tip_position()` method provides the position without the need to worry
  about how it was computed

But functions can also provide abstractions:
- TODO: `load_data()` we don't need to worry about how to load a PGM file if we know how to use the `load_pgm()` function


## Encapsulation

Encapsulation refers to two distinct (though related) concepts, and therefore be difficult to pin down. It can refer to the principle of bundling data and methods to operate on that data into a single unit (the class) &ndash; this is very strongly related to the concept of *abstraction*. Alternatively (and perhaps more importantly), encapsulation can also refer to the concept of [data hiding](https://en.wikipedia.org/wiki/Data_encapsulation) to protect data from unauthorized access (using access specifiers).

Encapsulation therefore aims to maintain the integrity of a system, by protecting its internal components and preventing direct manipulation other than through the interface provided. This allows us to use complex objects without worrying about causing accidental damage, because our classes have been designed to remain self-consistent and safe when used as intended.

Again, there are plenty of everyday examples of encapsulation:
- many electrical devices use non-standard, sometimes hidden screws to prevent users from trying to 'fix' their device.
- modern smartphones are locked down to prevent malicious or accidental damage to the operating system.
- trying to open up your laptop will most likely void your warranty!

All of these are examples of encapsulation: they aim to ensure the integrity of an object or system.

### How is this implemented in C++?

Encapsulation can be achieved in C++ by protecting the internal *state* of objects. The most common way is to use classes, storing the state of the object as private or protected attributes, along with suitably designed public methods to interact with these attributes safely. These methods need to provide both the abstraction (the public interface), and ensure the integrity of the data in the class.

TODO: For example, consider our Image class:
- its state consists of the image dimensions (integers) and the vector of intensities
- what if we wanted to resize an existing image? 
- could we just set the image dimensions to the desired size?

&rArr; no, since changing the image dimensions changes the number of pixels
- the vector of intensities would need to be resized to match!
- what if we wanted to preserve any intensities already present in the image?

The current implementation *protects* these attributes, ensuring they cannot be modified other than through the methods provided.


## Inheritance

TODO

Inheritance allows one class to derive from and extent another class, allowing strongly related objects to share common attributes and methods
- it allows for code re-use, simplifying the implementation and maintenance of shared functionality
- it is used to implement multiple sub-types that share a common set of features

Examples of inheritance include:
- cars that share a common chassis and engine, but can be customised with different bodywork, furnishings, and extras: e.g. Volkswagen Golf, Audi A3, and Skoda Octavia.
- laptops are often designed as a series, with a range of models sharing common attributes (chassis, screen, battery, etc), but different CPUs, memory, storage, etc. 

These are examples of making use of a common base, which can then be extended in different ways for specific products. This allows developers to optimise a single shared base, and spend more time on the features specific to each product.
 
### How is this implemented in C++?

Inheritance in achieved in OOP by allowing a *base class* to be inherited by one or more *derived classes*

- The data members of the base class are also present in any derived class - The derived class *is* a realisation of the base class

- The methods of the base class are also available to the derived class and external code
  - depending on the level of access provided and mode of inheritance

- Derived classes can *extend* the base class by adding more data members and providing additional functionality

- Derived class can also provide their own implementation of some of the methods of the base class 
  - this is the basis of [runtime polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/)

We have seen this in action in our robot arm project.


## Polymorphism

The word comes from Greek, and means 'many forms'. [Polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) refers to the ability to define different objects that provide the *same interface*. It allows us to focus on *using* the object, rather than worrying about *how* this is implemented

There are many day-to-day examples of polymorphism:

- cars all have a steering wheel and pedals
  - even though what these do may be implemented completely differently for different types of car
- bank accounts all have one or more account holders, balance, history of previous transactions, etc. 
  - but come in different variants: current, savings, investment, mortgage, ...
- many numerical problems can be represented as a *cost function*, which computes a *cost* for a given set of input parameters
  - solving these problems can be done by optimisation: finding the set of parameters that minimises the output cost function value
  - ... even though the internal calculations of the cost function may be completely different, and will not be known to the optimisation algorithm

These all involve objects with a known, common interface, but different implementations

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
  display (val);    // <= the compiler can deduce which version to invoke here
  
  ...
  std::string mesg = "not good!";
  display (mesg);   // <= the compiler can deduce which different version to use here
  ```

- **[Template functions](https://www.learncpp.com/cpp-tutorial/function-templates/) and [template classes](https://www.learncpp.com/cpp-tutorial/template-classes/)**: we will cover these in the next half of the course. 

  > Briefly, they provide the machinery for [generic programming](https://en.wikipedia.org/wiki/Generic_programming): we can define a function or class to operate on or contain one or more *generic* types. When the developers wants to use that function or class, the compiler works out what each of the *generic types* are (either from the context, or as specified explicitly), at which point the code for that specific realisation of the function or class can be produced.

#### Run-time or *dynamic* polymorphism

[Runtime polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) is useful when the system needs to interact with a generic type of object, but the specific type cannot be known at runtime, or may change at runtime. 

For example, we may need to design a control system for a robotic arm, which consists of modular components that can be connected together in different configurations. We might have parts for rotating cuffs, elbow joints, straight connectors, pincers or cutting tips, etc. The control systems needs to adapt to the specific configuration that the operator might have decided to use that day. We do not know which parts are going to be used, or how they are connected to each other: only that we have modular components that plug one into the next.

In OOP, this problem would be addressed by defining a generic *base* class to represent a component, including its *public interface*. Each individual component would then *derive* from that *base* class and provide a concrete *implementation* for that interface. 

As an analogy, consider this simple interface:

![music player buttons](assets/music_buttons.png)

Hopefully, you can all recognise this as the interface you would expect to see on any music player. We can think of this as the *interface* that any music player must implement. We can then define more specific types of music players (e.g. CD, MP3, online streaming, etc.), each of which must provide the same *interface*, but also the specific *implementation* for what each button actually does. In this example, the *base* describes the expected interface, without necessarily providing any specific implementation for what the buttons actually do. Then, for any specific type of music player, *derived* classes can *inherit* from the *base* class and *override* the relevant methods, providing concrete implementations for each of these buttons. 

We will cover this in more detail in later sessions. 

---

> [!WARNING]
> We may move this bit to a later session...


# Relationships between classes

A fundamental aspect of OOP design is to break up a problem into distinct *objects*, and identify the *relationships* between these objects. 

When designing an OOP solution, the first challenge is to identify which aspects of the problem should be represented as distinct classes. The general rule is that each class should have a clear, distinct role or *responsibility* (this is also known as the [single responsibility principle](https://www.geeksforgeeks.org/single-responsibility-in-solid-design-principle/)). 

The next challenge is to specify how these classes and objects relate to each other. There are different types of relationships in OOP, including notably:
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

# Program design

**TODO: examples and exercises to think about how to break up a problem into classes.**

