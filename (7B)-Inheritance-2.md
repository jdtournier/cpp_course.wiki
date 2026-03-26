[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# Run-time polymorphism

So far, we have used inheritance to allow us to define a common base class to centralise common attributes and/or methods, which can then be used by derived classes to avoid code duplication, and/or provide a uniform interface for certain types of objects, which makes their use in other code simpler and more predictable (they all provide at least the same basic public interface). 

However, this still does not allow for *run-time* or *dynamic polymorphism*: the ability to write our code to operate of *any* object of some generic type, without the need for that code to already know which specific sub-type (derived class) it is interacting with. 

To illustrate this distinction, imagine that we wish to design some code to operate a generic car. We can design a base class to expose the expected public interface: methods to control the position of the steering wheel, throttle, brakes, indicators, etc. These controls are *generic*, and we can expect any car to provide them. However, the way these controls actually work under the hood may be completely different (the throttle for an electric motor *really* doesn't work the same way it does for a diesel engine!). 

As described so far, any class that derives from our base class can provide its own implementation of exactly what these controls do, but doing so implies *function hiding*: it is just another method whose implementation is only known if we have complete knowledge of the derived class. The implications of this is that if we were to write a function to operate the car, and provide an instance of our base class to that function, it would only be able to invoke the version of the methods defined for the base class. Likewise, if we were to provide an instance of a specific derived class to that function, it would only be able to invoke the version of the methods defined for *that* derived sub-type. In other words, the code needs to be written for that specific class, and cannot be used in any meaningful sense with any other subtype.

> [!NOTE]
> This does not imply that there is no value in using inheritance here: it is still useful as a tool to avoid code duplication and reducing the maintenance burden. But if we wish to be able to *switch at runtime* between different derived classes that all inherit from the base class (i.e. different sub-types of the same generic type), then we need something more.

## Upcasting: pass by reference

One way to get closer to the ability to write generic code that can be used with all derived classes, is to write a function that accepts a *reference* to an object of base class type: that function can then interact with any object of that type using its known public interface, including all common functionality, etc. Since all derived classes are also, in a very real sense, instances of the base class in their own right (they contain all the same attributes and methods, even if they provide their own, additional attributes and methods), we can pass an instance of a derived class to that function, even if it expects a reference to the base class. 

For example, we could write a function to print out basic information about a `GenericDevice` (using the [example from the last session]((7A)-Inheritance-1#writing-the-base-class)): 
```cpp
void print_device_info (const GenericDevice& device) 
{
  std::cout << std::format (
        "Device: {}, product {}, serial {} ({}), firmware version {}, last calibrated {}\n", 
            device.get_device_type(), device.get_product_number(), 
            device.get_serial_number(), device.get_manufacturer(), 
            device.get_firmware_version(), device.get_last_calibration_date());
}
```
which we can invoke on any object of a class *derived* from `GenericDevice`:
```cpp
HeartRateMonitor heart_monitor;

...

print_device_info (heart_monitor);
```
This works because our `print_device_info()` method only uses methods declared for `GenericDevice`: there is nothing specific to any derived class(es), and since the derived class (`HeartRateMonitor` in this case) is a `GenericDevice` (with a few additional attributes & methods), the compiler can *upcast* the `HeartRateMonitor` object and legitimately treat it as an instance of `GenericDevice`. 


## Static binding

What happens when our function invokes a method of the base class that has been re-declared in the derived class? In other words, a base class method that has been hidden by the derived class, for example:
```cpp
void log_initialisation (GenericDevice& device) 
{
  debug::log ("initialising device " + device.get_device_type() + "...");
  ...
  device.initialise();
  ...
  debug::log ("device " + device.get_device_type() + " initialised successfully");
}
```
If we invoke this function, providing an object of a derived type with its own (statically bound) version of the `initialise()` method (as is the case for the `HeartRateMonitor` derived class), which version of the method is actually called within the `log_initialisation()` call?
```cpp
HeartRateMonitor heart_monitor;
...
log_initialisation (heart_monitor); // <- which version of initialise() will be invoked?
```

Because the `device` is a reference to a type `GenericDevice`, the compiler can only use the `GenericDevice` method: this will not perform the customised initialisation required for the `HeartRateMonitor` class! This is probably not what we wanted. If we want to be able to invoke the correct implementation of a base class method as implemented in the derived class, we need to learn how to use *virtual methods*.



> [!WARNING]
> It is also possible to pass the object by value:
> ```cpp
> void print_device_info (GenericDevice device) {
>   ...
> }
> 
> HeartRateMonitor heart_monitor;
> ...
> print_device_info (heart_monitor);
> ```
> In this case, when the `print_device_info()` function is invoked, a full *copy* of the `heart_monitor` is created and passed to the function. As explained previously, this can be inefficient if the class is large. But more importantly, because the function is expecting a variable of type `GenericDevice`, the compiler can only copy the `GenericDevice` portions of `heart_monitor`: it will not copy the additional attributes that were added to the `HeartRateMonitor` class. This can have unintended consequences, especially if the class contains more advanced features (virtual methods). 
>
> For this reason, you should *always* pass by (const) reference (unless you *really* know what you're doing). 


# Virtual methods and dynamic binding

Virtual methods provides a means of declaring a method in the base class, which any derived class can then *override* with their own implementation (if they need to). This works by inserting the `virtual` function specifier at the start of the method's declaration:
```cpp
class GenericDevice {
  public:
    GenericDevice ();

    virtual void initialise ();   // <- the method is now declared virtual

    ...
};
```
Now, when this specific method is re-declared in the derived class, it will *override* the base class's implementation with its own:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    void initialise () override;   // <- this method now overrides the base class version
    ...
};
```
In the above, the `override` keyword is technically optional, but it is considered best practice to include it: the compiler will verify that this method does indeed override the corresponding virtual method from the base class (it will raise an error if that is not the case), and it signals to users of our class that this method is an override of a virtual method from the base class (which is often useful to know, but not otherwise immediately obvious!).

As was the case when using static binding, the derived class can call the base class's version of the virtual method if required, using the same syntax:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    void initialise () override {
      GenericDevice::initialise();     // <- call base class version like this

      // perform additional operations as required here
    }

    ...
};
```

Having declared this method as virtual, the compiler can now insert the code required to ensure that the correct implementation of the method is invoked when provided with a reference to the base class. Using our previous example:
```cpp
void log_initialisation (GenericDevice& device) 
{
  debug::log ("initialising device " + device.get_device_type() + "...");
  ...
  device.initialise();  // <- method is virtual
  ...
  debug::log ("device " + device.get_device_type() + " initialised successfully");
}
```
Now, if we invoke this function for an object of type `HeartRateMonitor`, which *overrides* the virtual `initialise()` method, the correct initialisation will be performed:
```cpp
HeartRateMonitor heart_monitor;
...
log_initialisation (heart_monitor); // <- will invoke HeartRateMonitor::initialise(), as expected
```

The process of selecting the appropriate implementation of the virtual method *at runtime* is called [*dynamic binding*](geeksforgeeks.org/cpp/dynamic-binding-in-cpp/) or *dynamic dispatch*. 

> [!NOTE]
> How does this work? When a method is declared `virtual`, the compiler inserts additional attributes in our class, to allow objects of that class (or any derived objects) to keep track of the correct specific implementations of these virtual methods. This structure is called the [*virtual table*](https://www.geeksforgeeks.org/cpp/vtable-and-vptr-in-cpp/) (often shortened as *vtable*).


<br>

> ▶️ Carrying on with the filter exercise from [the last session]((7A)-Inheritance-1), modify the filter base class so that its `describe()` and function call operators are `virtual`, and modify all derived class accordingly. Ensure your program compiles and runs as expected. 
>
> **[Click here to access the initial project files](../tree/main/examples/7B/signal_processing/)**
>
> *[🔍 check your answer](../tree/7B_filter_virtual/examples/7B/signal_processing/) (or check the [diff](../commit/7B_filter_virtual))*


<br>

> ▶️ Carrying on from the previous exercise, and add a new *combination* filter, which allows the user to define a filter that is composed of two other existing filter. Like all other filters, this should inherit from your generic filter base class, and hold two *references* to other generic filters, which should be set in the constructor. The function call operator should return the result of applying the first filter, then the second filter, on the input signal. The `describe()` method should report both filters used on the terminal. 
>
> Use your new combination filter to collapse your filter chain into one single filter. Start by merging the first two filters into a single combined filter. Then merge that combined filter with the next stage into another combined filter. Then, merge that combined filter with the final stage into a third combined filter. Finally, use that single filter in the `for` loop, and verify that it does indeed perform the same actions as the individual stages. Also verify that the description of the combined filter shows all the information about the individual stages in the processing chain, in the right order. 
>
> *[🔍 check your answer](../tree/7B_filter_combo/examples/7B/signal_processing/) (or check the [diff](../commit/7B_filter_combo))*

<br>


## Defining interfaces and implementations

The ability to declare a base class with common attributes and methods, some of which can be `virtual` to allow derived classes to override the default implementation, forms the basis of runtime polymorphism. The base class declares the *interface* expected for objects of that type, and derived classes provide the specific implementation for these methods to perform the expected actions. 

Coming back to our `GenericDevice` class, we can now declare relevant `virtual` methods, in addition to other (non-virtual) methods for those methods that derived devices shouldn't need to override:
```cpp
enum class Status { Pending, Failed, Ready };

class GenericDevice {
  public:
    GenericDevice ();

    // these methods are virtual since their implementation will be device-specific:
    virtual void initialise (); 
    virtual void reset (); 
    virtual void shutdown (); 
    virtual Status get_status () const;

    // these methods do not need to be virtual since devices will all work the same way:
    const std::string& get_manufacturer () const { return m_manufacturer; }
    int get_product_number () const { return m_product_number; }
    int get_serial_number () const { return m_serial_number; }
    int get_firmware_version () const { return m_firmware_version; }
    int get_last_calibration_date () const { return m_last_calibration; }

  private:
    // these attributes are common to all derived classes:
    std::string m_manufacturer;
    int m_product_number, m_serial_number;
    int m_firmware_version;
    int m_last_calibration; // YYYYMMDD format;
};



class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    // derived classes can override any virtual method if required, but they don't have 
    // to if the implementation provided by the base class is sufficient!  
    void initialise () override; 

    double get_current_heart_rate () const;
    bool is_critical() const { return get_current_heart_rate() < m_critical_threshold; }

  private:
    std::array<double,10> m_beat_times;
    const double m_critical_threshold = 40.0;
};
```

## Abstract classes & pure virtual methods

In some cases, we may have a situation where the base class has no sensible default implementation for some of its methods. In this case, we can specify the affected virtual methods as [pure virtual](https://www.geeksforgeeks.org/cpp/pure-virtual-functions-and-abstract-classes/). This is done by adding `= 0` after the method declaration, like this:
```cpp
class GenericDevice {
  public:
    GenericDevice ();

    virtual void initialise () = 0;   // <- this method is now pure virtual
    ...
};
```
This means we no longer need to provide an implementation of this method for the base class. But it also means that it is incomplete, and *we can no longer create objects of this class*! For this reason is now referred to as an *abstract class*: it provides a blueprint for other classes of that type, but cannot itself be instantiated.

It may seem odd to declare a class, but then be unable to actually create any objects of that type, but if you think about it, it makes sense: how can we create an instance of a `GenericDevice`, when we don't know what kind of device it might be? We don't know how to initialise it, or how to query its status, as this relies on the specific hardware interface for that device, and how it is connected to the main system, etc. In this case, we can set up an abstract `GenericDevice`, providing pure virtual functions to *declare* a common public interface for all the devices we need to handle, and let the derived classes provide the device-specific implementations for each type of device.

This allows us to write code that can interact with a `GenericDevice` device, but since we can't create objects of that specific type, our code will only actually interact with *derived* classes (such as `HeartRateMonitor`) &ndash; but our code will be able to use the public interface defined by the `GenericDevice` base class, knowing that every virtual method it invokes on that object will use the appropriate implementation for that type of device.  

<br>

> ▶️ Carrying on from the previous exercise, modify your filter base class to make its two virtual methods *pure virtual*. Compile and run your program to test its operation. Try to instantiate the filter base class on its own to verify that the compiler will indeed prevent this from happening, as expected. 
>
> *[🔍 check your answer](../tree/7B_filter_abstract/examples/7B/signal_processing/) (or check the [diff](../commit/7B_filter_abstract))*

<br>


# Storing and passing base class objects

## Pass by reference

We mentioned earlier that for this work, we need to provide an instance of the derived class as a *reference* to the base class. This allows us to write generic code for the base class, without any knowledge of any derived classes, and yet have to code work correctly with any derived class &ndash; as long as the derived class implements all the expected components of the public interface declared in the base class.

The reason this is possible is because a derived class is a full-blown instance of the base class in its own right: it contains all the attributes and methods of the base class (as well as additional attributes and methods specific to the derived class). We can declare a reference to a base clas type, that actually refers to an object of a derived class (as long as it derives from that base class). For example:
```cpp
class Base {
  public: 
    Base();
    virtual void do_something() = 0;  // <- pure virtual: Base is an abstract class

  private:
   int m_some_variable;
};

class Derived : public Base {
  public:
    Derived ();
    void do_something() override {   // <- provide implementation specific to Derived class
       ...
       // do something relevant to the Derived class
       ...
    }
    ...
  private:
    int m_some_other_member;
};
```
We can use this elsewhere in our code, for example:

```cpp
int main ()
{
  Derived d;

  Base& ref (d);    // <- create a reference to an object of type Base, 
                    //    but actually set to an object of type Derived

  ref.do_something();  // <- invokes Derived::do_something(), even though ref has type Base&

  return 0;
}
```
Or alternatively, by passing it to a function that accepts an argument of type `Base&`:
```cpp
void run_program (Base& obj) 
{
  ... 
  obj.do_something();  // <- also invokes Derived::do_something(), even though obj has type Base&
 ...
}

int main ()
{
  Derived d;
  run_program (d);
  return 0;
}
```

## Pass by pointer

An alternative way to pass a derived object to a part of the code that expects a base class, is to pass its memory address through a [pointer]((2B)-Arrays-and-Standard-Library-containers#pointers). This is very similar to passing a reference, and looks like this:
```cpp
int main ()
{
  Derived d;

  Base* ptr = &d;    // <- create a pointer to an object of type Base, 
                    //    but actually set to the address of an object of type Derived

  ptr->do_something();  // <- invokes Derived::do_something(), even though ref has type Base*

  return 0;
}
```
Or alternatively, by passing it to a function that accepts an argument of type `Base*`:
```cpp
void run_program (Base* p_obj) 
{
  ... 
  p_obj->do_something();  // <- also invokes Derived::do_something(), even though p_obj has type Base*
 ...
}

int main ()
{
  Derived d;
  run_program (d);
  return 0;
}
```

The decision as to whether to use a pointer or a reference depends on a number of factors. In general:
- Prefer a reference unless you need to use a pointer
- A reference provides stronger guarantees: it must be properly initialised to point at an existing instance of that type (or any sub-type)
- The syntax for a reference is the same as it would be for a standard variable
- A reference cannot however be changed to point to a different object after its construction. This makes it difficult to use in situations where we wish to 'swap out' the object at runtime.
- It is not possible to create an empty reference (i.e. a reference that does not refer to an existing instance). This makes it difficult to use in situations where the object to use is assigned at some later point in the code.
- In situations where we wish to declare a variable to refer to the object, but we need to be able to set that variable at some later point to refer to a different object, we may need to use a pointer. 

An example where a pointer may be required is if we have a class that holds a handle (or multiple handles) to object derived from the base class:
```cpp
class DeviceSocket {
  public:
    DeviceSocket () : m_dev (nullptr) { }   // <- note: we initialise the pointer to an 
                                            //    empty address, since it points to nothing

    void set_device (GenericDevice* device) { m_dev = device; }

    void initialise () { 
     // initialise socket, etc.
     if (m_dev != nullptr)    // <- note: we need to check whether pointer is set before 
       m_dev->initialise();   //    we can use it, otherwise we will crash the program!
    }

  private:
    GenericDevice* m_dev;
};
```
The code snippet above allows us to 'plug in' a device at some later point, and change what device is plugged in at some later point:
```cpp
int main()
{
  HeartRateMonitor heart_monitor;
  ...
  DeviceSocket socket;       // <- socket initially has nothing plugged in
  ...
  // note that we now need to pass the memory address of the object, using the & operator:
  socket.set_device (&heart_monitor);  // <- socket now has heart monitor plugged in
  ...

  BloodOxygenMonitor spo2_monitor;  // <- another class derived from GenericDevice

  socket.set_device (&spo2_monitor);  // <- socket now has blood oxygen monitor plugged in
  ...
  return 0;
}
```

> [!IMPORTANT]
> In the examples above, we have deliberately left out any mechanism for memory management. In any practical implementation, it is critical to have systems in place to keep track of which part of the code 'owns' each object and is responsible for its destruction. Dealing with this requires an understanding of the concept of *ownership* and *lifetime*. In the example above, the objects provided to the `DeviceSocket` are expected to outlast the socket: if they are destroyed before the socket has finished using them, the socket will then be holding a pointer to an object that no longer exists! This Hopefully that'll be resolved by their introduction of their new attendance monitoring system (this is the main motivation for it!).can lead to crashes or other undefined behaviour. These considerations are however beyond the scope of this course.

## Pass by copy

Taking a *copy* of the class would not allow this to work, as the base class can only hold the attributes listed in its declaration: it has been allocated with just enough memory to hold those attributes, and nothing more. Furthermore, the copy would necessarily be strictly of the base class type, and invoking its virtual methods will (most likely) invoke the base class version (assuming it even has them defined!). If it invoked the derived class version, it may very well crash the program if the overriden methods require access to member variables and attributes specific to the derived class &ndash; which don't exist in the copy!

This issue of partial copying of derived classes, with only the base class portions being copied, is sometimes called [object slicing](geeksforgeeks.org/cpp/object-slicing-in-c/). 

Note that this issue also prevents the creation of vectors of type base class: since a `std::vector` holds its contents by copy, a `std::vector<GenericDevice>` cannot hold any objects of the derived types, since it assumes each of its elements has the same size as the `GenericDevice`. Every element in the vector will be sliced as explained above, leading to unexpected behaviour and crashes. If you need to maintain a list of derived objects, there are other ways, including a `std::vector` of pointers to the base class, or other suitable containers from the Standard Template Library.

Moreover, if the base class is abstract, the compiler will not allow instances of the base class type to exist &ndash; whether instantiated independently or copied from a derived class. It is simply not possible to declare variables of an abstract base class type, or a `std::vector` containing that type!





