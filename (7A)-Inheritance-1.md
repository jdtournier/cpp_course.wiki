[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)


# What is inheritance?

Inheritance refers to the ability to define a *derived* class that extends a *base* class. The derived class *inherits* all the properties of the base class, and can provide its own implementation of some methods. The derived class can store additional data members in addition to those inherited from its base class.

This is used to address a broad range of problems, where there is a generic type of object (the *base class*), and one or more sub-type of this object (*derived classes*). The base class can provide generic implementations of common methods and functionality, and derived classes can provide their own implementation if required, and any additional functionality it may require.

## Examples of inheritance

### Computer devices

There are many examples of inheritance relationships. Consider a computer mouse (pointing device). There are many different types of pointing devices:

  - connected via PS/2, USB, bluetooth, ...
  - with/without scroll wheel, middle button, extra buttons, ...
  - sometimes users use a touchscreen or tablet

![pointing devices](assets/pointing_devices.png) 

The software on the computer shouldn't need to know what *type* of pointing device is connected: it just needs to know how to *interact* with these devices in a consistent manner.

We can design a *base class* to represent a generic pointing device, which provides the basic information and the *interface* required for *any* pointing device, along with any basic shared functionality common to all such devices. We can then create *derived classes* that *inherit* from this base class, with each derived class providing the specific *implementations* of the interface. The software application can then be provided with an *instance* of the appropriate derived class, and only needs to know how to *interact* with the base class. 

### Music player

Another example, already introduced in a previous session, is a music player. Devices to play music typically provide an interface with these buttons:

![music buttons](assets/music_buttons.png)

We can design a *base class* to represent a generic music player, which provides the basic information and the *interface* required for *any* music player, along with any basic shared functionality common to all music players. We can then create *derived classes* that *inherit* from this base class, with each derived class providing the specific *implementations* of the interface. The software application can then be provided with an *instance* of the appropriate derived class, and only needs to know how to *interact* with the base class. In this case, this would allow a user interface to be created to control any music player, which would be capable of controlling music from a variety of sources (CD, streaming, local library, etc.).

# How does this work?

To illustrate the benefit and basic syntax of inheritance, consider a situation where a bedside patient monitoring system can be connected to various devices, such as a heart rate monitor, a pulse oximeter, a blood pressure monitor, etc. Each of these devices needs to provide some basic functionality to meet regulatory requirements and enable common functionality. For example, all devices should be able to report their manufacturer, product number, serial number, firmware version, and last calibration date. They should also provide functionality to initialise the device when first plugged in, and provide their current status (e.g. pending, ready, failed, etc.).

If we start with the heart rate monitor, this might look like this:
```cpp
enum class Status { Pending, Failed, Ready };

class HeartRateMonitor {
  public:
    HeartRateMonitor ();

    void initialise (); 
    Status get_status () const;

    const std::string& get_manufacturer () const { return m_manufacturer; }
    int get_product_number () const { return m_product_number; }
    int get_serial_number () const { return m_serial_number; }
    int get_firmware_version () const { return m_firmware_version; }
    int get_last_calibration_date () const { return m_last_calibration; }

  private:
    std::string m_manufacturer;
    int m_product_number, m_serial_number;
    int m_firmware_version;
    int m_last_calibration; // YYYYMMDD format;
};
```
Note that this only provides the basic requirements for any device, and doesn't even provide any functionality specific to its actual role: heart rate monitoring! 

If we now start writing the code for the pulse oximeter, the blood pressure monitor, or any other device, we'll find ourselves writing *exactly* the same code &ndash; the only difference being the name of the class (and hence the name of the constructor). We would need to duplicate this code for any device we may wish to add to the system: this is a lot of code duplication! More importantly, we would need *replicate* any modifications to this code for all these devices if we ever need to fix, modify or extend this common base at any time in the future: this increases the scope for errors (if we forget to replicate these modifications for one of the devices, or make a mistake in the process), and increases the maintenance burden. 

A better solution would be to define the common functionality we expect for *all* compatible devices, and allow specific devices to build on this common foundation as required. This is exactly the problem that inheritance is designed to address.

## Writing the base class

A base class is written as any regular class. There are any no specific requirements, other than ensuring that the problem is well suited to the use of inheritance. The base class is not influenced by its derived classes, or how many times it may be inherited, or even *whether* it will be inherited. In our case, we can simply declare our base class as being essentially the same as what we wrote above:
```cpp
enum class Status { Pending, Failed, Ready };

class GenericDevice {
  public:
    GenericDevice ();

    void initialise (); 
    Status get_status () const;

    const std::string& get_manufacturer () const { return m_manufacturer; }
    int get_product_number () const { return m_product_number; }
    int get_serial_number () const { return m_serial_number; }
    int get_firmware_version () const { return m_firmware_version; }
    int get_last_calibration_date () const { return m_last_calibration; }

  private:
    std::string m_manufacturer;
    int m_product_number, m_serial_number;
    int m_firmware_version;
    int m_last_calibration; // YYYYMMDD format;
};
```

## Writing the derived class

A derived class on the other hand does need to state which class it is inheriting. To do this, we can simply list the base class within the derived class's declaration, immediately after the name of the derived class (followed by a colon `:`). This looks like this:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();
};
```
In the above, you will note the use the `public` keyword immediately before the name of the base class. This is the [access specifier for inheritance](https://www.geeksforgeeks.org/cpp/cpp-inheritance-access/), and controls the level of access to members of the base class when inherited in the derived class. We will describe this in more details later. 

The above code states that the `HeartRateMonitor` class *derives* from or *inherits* the `GenericDevice` base class. This means that the `HeartRateMonitor` class now contains all the attributes and methods of the `GenericDevice` class, as if we had inserted them directly into the derived `HeartRateMonitor` class. In a very real sense, the `HeartRateMonitor` class is now a realisation of the `GenericDevice` class &ndash; and can extend it as necessary.

## Extending the derived class

We can add attributes and methods to the derived class as we would normally. For example:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    double get_current_heart_rate () const;
    bool is_critical() const { return get_current_heart_rate() < m_critical_threshold; }
  
  private:
    // store the times of the last 10 beats, from which beats per minute can be computed:
    std::array<double,10> m_beat_times;   
    // the threshold below which an alarm should sound:
    const double m_critical_threshold = 40.0;
};
```
The class now contains the necessary attributes required for the class to fulfil its purpose: in this case, the times of the last few cardiac beats (so that we can compute the heart rate in beats per minute over the last few cardiac cycles), and the value of the threshold considered critical (when the system should sound an alarm, for example). 

However, it is important to note that the `HeartRateMonitor` class *also* contains all the attributes provided in its base class, `GenericDevice`: it also contains the attributes for the manufacturer, product and serial numbers, firmware version and date of last calibration:

|      | `GenericDevice` |  `HeartRateMonitor`  | type  | size |
|:----:|:-------:|:-----:|:-----:|:----:|
| `m_manufacturer` | &#x2713; | &#x2713; | `std::string` | 32 bytes |
| `m_product_number` | &#x2713; | &#x2713; | `int` | 4 bytes |
| `m_serial_number` | &#x2713; | &#x2713; | `int` | 4 bytes |
| `m_firmware_version` | &#x2713;| &#x2713; | `int` | 4 bytes |
| `m_last_calibration` | &#x2713;| &#x2713; | `int` | 4 bytes |
| `m_beat_times` |        | &#x2713; | `std::array<double,10>` | 80 bytes |
| `m_critical_threshold` |        | &#x2713; | `double` | 8 bytes |
| **total size** | **48 bytes** | **136 bytes** |  |  |

An instance of the derived class is therefore at least as big (in terms of its size in memory) as an instance of its base class, and typically larger since it will often contain additional attributes. 

Likewise, the derived class *also* provides all the methods declared in its base class. We can declare an instance of our `HeartRateMonitor` class, and invoke (public) methods of the `GenericDevice` base class as if we had declared them directly within the derived class:
```cpp
HeartRateMonitor heart_rate_monitor;
...
std::cout << "Heart rate monitor device\n"
          << "  Manufacturer:     " << heart_rate_monitor.get_manufacturer() << "\n"
          << "  Product number:   " << heart_rate_monitor.get_product_number() << "\n"
          << "  Serial number:    " << heart_rate_monitor.get_serial_number() << "\n"
          << "  Firmware version: " << heart_rate_monitor.get_firmware_version() << "\n";
```
Note however that the methods inherited from the base class only have access to attributes that were also declared in the base class. In general, the base class has no 'knowledge' of which class it may be inherited by, and therefore cannot have access to any of its derived classes attributes. Therefore, methods inherited from `GenericDevice` can only perform actions that relate to a `GenericDevice`. 

> [!IMPORTANT]
> Remember that a class is a *type*: it is merely the *blueprint* for objects of that type. By defining a class that inherits from another base class, we are in effect declaring a different *type* or *blueprint* that *extends* the blueprint of the base class. 

## Access specifiers

We have already encountered the `public` & `private` access specifiers in the context of class attributes and methods. But what access will the derived class have to its base class's members? And what access will code external to our derived class have to the base class members? This is controlled by the access specifier that we use in our derived class's declaration:
```cpp
class HeartRateMonitor : public GenericDevice {
…
```
The `public` keyword in the above states that public members of the base class (`GenericDevice`) will also be public in the derived class (`HeartRateMonitor`). The private members of the base class will however remain private to the base class, and will not be directly accessible from the derived class (providing access to these members in a derived class would invalidate the notion of `private`). 

### The `protected` access specifier

There is another access specifier that we have not mentioned so far: [`protected`](https://www.geeksforgeeks.org/public-vs-protected-in-c-with-examples/). This is often used instead of `private` in classes that are destined to be inherited by other derived classes. It functions in the same way as far as code external to our class is concerned: we still cannot directly access protected members from outside our class. However, we *can* access these members from *derived classes*. This is useful since derived classes often need privileged access to otherwise private members of their base class.

For example, we could modify our `GenericDevice` base class so that the date of last calibration is protected, rather than private:
```cpp
enum class Status { Pending, Failed, Ready };

class GenericDevice {
  public:
    GenericDevice ();

    void initialise (); 
    Status get_status () const;

    const std::string& get_manufacturer () const { return m_manufacturer; }
    int get_product_number () const { return m_product_number; }
    int get_serial_number () const { return m_serial_number; }
    int get_firmware_version () const { return m_firmware_version; }
    int get_last_calibration_date () const { return m_last_calibration; }

  protected:
    int m_last_calibration; // YYYYMMDD format;

  private:
    std::string m_manufacturer;
    int m_product_number, m_serial_number;
    int m_firmware_version;
};
```
This allows the derived class, `HeartRateMonitor`, to access that attribute, and in this case to set the date of last calibration itself:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    double get_current_heart_rate () const;
    bool is_critical() const { return get_current_heart_rate() < m_critical_threshold; }

    // Method to perform the requirement calibrations for the device:
    void calibrate () {
      // perform all necessary checks, etc. ...

      m_last_calibration = get_date();   // <- this works because m_last_calibration is protected!
    } 
  
  private:
    // store the times of the last 10 beats, from which beats per minute can be computed:
    std::array<double,10> m_beat_times;   
    // the threshold below which an alarm should sound:
    const double m_critical_threshold = 40.0;
};
```

The following table shows how base class members change their access level in the derived class based on the inheritance type used:

| Base Member Access | Public Inheritance | Protected Inheritance | Private Inheritance |
| :--- | :--- | :--- | :--- |
| **Public** | Public | Protected | Private |
| **Protected** | Protected | Protected | Private |
| **Private** | Inaccessible | Inaccessible | Inaccessible |

> [!NOTE]
> In practice, it is common for base class attributes to be `protected`, and for derived classes to inherit via `public` inheritance. This ensures that public base class methods remain public in the derived class, and still provides access to protected base class members within the derived class.
>
> If you are considering the use of private or protected inheritance, you should consider simply using composition rather than inheritance: make the base class a *member* of your derived class (while noting that these classes would then no longer be *base* and *derived*...).


When a class is intended to be inherited, we need to consider:
- which elements should remain entirely `private` to that class
- which elements should remain `protected`, but nonetheless accessible to derived classes
- which elements should be `public` and usable from anywhere else in the code


## Class constructors

In C++ inheritance, constructors follow a strict "bottom-up" initialization process. Even though you are creating a *derived* object, the *base* portion of that object must be fully initialised before the *derived* part can be initialised. This is to ensure that when initialising the derived class, any operations that rely on the availability of correctly initialised base attributes can function as expected. 

When a derived class is instantiated, its constructor is invoked &ndash; but that will immediately trigger the execution of its base class's constructor first. And if its base class is itself derived from another base class, that class's constructor will be called first, and so on up the hierarchy. Formally, this is written as:
```cpp
class Base {
  public: 
    Base ();
};

class Derived : public Base {
  public:
    Derived () : Base (), m_member (0) { }
    ...
  private:
    int m_member;
};
```

In the member initialiser list for the `Derived` constructor, you'll note that the base class's constructor is invoked first. If there is no explicit call to the `Base` class constructor, its default constructor will *implicitly* be invoked anyway. Furthermore, the `Base` class constructor must appear *first* on the initialiser list, before any attempt to initialise the other attributes of the `Derived` class. 


### Passing Arguments to Base Constructors

If the base class has a parameterised constructor, the derived class can explicitly call it within the member initializer list. For example:
```cpp
class Base {
  public: 
    Base ();
    Base (int x, const std::string& name) :  // <- parameterised constructor
        m_x (x), 
        m_name (name) { }

  private:
   int m_x;
   std::string m_name;
};

class Derived : public Base {
  public:
    Derived (int x) : 
        Base (x, "derived"),  // <- invoked here
        m_member (0) { }
    ...
  private:
    int m_member;
};
```

In the example above, the `Base` class has a parameterised constructor that accepts an `int` and a `std::string` as arguments. This constructor can be invoked to initialise the `Base` class portion of the `Derived` class by explicitly invoking it with the required arguments within its member initialised list. Note that arguments passed to the base class constructor can be arguments that were provided to the `Derived` class's constructor, or any other variable available within that scope. 

> [!NOTE]
> If the `Base` class does not have a default constructor, the derived class *must* invoke the relevant parameterised constructor: the compiler cannot otherwise figure out which constructor to use for the base class, or what arguments to provide to it!

We can apply this to our `GenericDevice` class to store the type of device as a human-readable string:
```cpp
class GenericDevice {
  public:
    GenericDevice (const std::string& device_type) : m_device_type (device_type) { 
      // query hardware to get product & serial numbers, etc. 
    }

    ...

    const std::string& get_device_type () const { return m_device_type; }

    ...

  private:
    const std::string m_device_type;
    ...
};
```
(We only show the relevant changes in the above code snippet) 

The `GenericDevice` class no longer has a default constructor: we have defined an explicit constructor, which disables the implicit declaration of the default constructor. This means any derived class now needs to explicitly invoke the non-default constructor as part of its own initialisation, and this must be done as the first entry in the member initialiser list:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor () : GenericDevice ("heart rate monitor") { }

    ...
};
```
This ensures that all derived devices provide a description of the type of device they represent. 


## Class destructors

Likewise, when the derived class goes out of scope or is otherwise destroyed, its destructor will be invoked. This will automatically also invoke its base class's destructor &ndash; however, this time the destructors will be invoked in *reverse* order: derived class first, then base class. This is to ensure that any operations in the derived class that rely on the availability of attributes in the base class can function correctly. The base class destructor does not rely on or otherwise have any knowledge of any of its derived classes, so can safely be invoked after the derived destructor.

<br>

> ▶️ Set up a new project by copying the files at the link below:
>
> **[Click here to access the initial project files](../tree/main/examples/7A/signal_processing)**
>
> This code generate signal consisting of a sinusoid waveform with random Gaussian noise. Make sure you are able to compile and run the code.
>
> The task is to write a base class to represent a generic signal filter. This base class should store the name of the filter as an attribute, and provide a `describe()` method to produce a string, allowing the filter to describe itself. The filter should also provide a [function call operator overload]((5A)-Operator-overloading#overloading-the-function-call-operator), accepting a signal value, and returning the filtered value, both stored as variables of type `double`. For the base class, the function call operator should simply return its argument (it acts as a pass-through: the input signal is the output signal).
>
> Once you've set up your base class, write a class that derives from it and implements a simple *gain* filter, whose purpose is to amplify (multiply) the signal by a specified factor (the gain). You should be able to specify the gain in the constructor. Ensure the function call operator is defined and performs the expected action. 
>
> Finally, test your filter by applying it to the signal generated in `main()`. This should involve creating an instance of your filter, allowing you to specify its gain. Use your filter's `describe()` method to report on the terminal. You should then be able to loop over the signal values, and for each value, apply the filter and store the filtered value into a new signal vector. Check that your filter performs as expected by plotting the filtered signal alongside the original signal.
>
> *[🔍 check your answer](../tree/7A_filter_gain/examples/7A/signal_processing/) (or check the [diff](../commit/7A_filter_gain))*

<br>

> ▶️ Carrying on with the previous exercise, add another filter, derived from your base filter, to add a constant *offset* to the input signal, with the value of the offset provided to the constructor. Again, create an instance of your filter, report its description on the terminal, and test it in your `main()` function.
>
> *[🔍 check your answer](../tree/7A_filter_offset/examples/7A/signal_processing/) (or check the [diff](../commit/7A_filter_offset))*

<br>

> ▶️ Carrying on with the previous exercise, add another filter, derived from your base filter, to *clamp* the signal within a defined $[ -r r ]$ range. In other words, the output signal is $-r$ if input signal < $-r$, $r$ if input signal > $r$, and left unmodified otherwise. The value of the range *r* should be provided to the constructor. Again, create an instance of your filter, report its description on the terminal, and test it in your `main()` function.
>
> *[🔍 check your answer](../tree/7A_filter_clamp/examples/7A/signal_processing/) (or check the [diff](../commit/7A_filter_clamp))*

<br>

> ▶️ Carrying on with the previous exercise, add another filter, derived from your base filter, to *smooth* the signal by producing the average of the previous $N$ values. In other words, the output signal is the arithmetic mean of the last $N$ values provided to the filter. For this to work, your averaging filter will need to keep a record of the last $N$ values (we recommend using a [ring buffer structure](https://en.wikipedia.org/wiki/Circular_buffer) for this). The number of values to include in the averaging should be provided to the constructor. Again, create an instance of your filter, report its description on the terminal, and test it in your `main()` function.
>
> *[🔍 check your answer](../tree/7A_filter_average/examples/7A/signal_processing/) (or check the [diff](../commit/7A_filter_average))*

<br>



# static binding & function hiding

As we saw earlier, the base class can provide methods, and the derived class can also provide its own methods. If the base class methods are public, and the derived class uses public inheritance, then the base class's public methods will also be available as public methods in the derived class: they will become part of the derives class's public interface. 

But what happens if the derived class provides a method that has the same name as a method from the base class? For example:
```cpp
enum class Status { Pending, Failed, Ready };

class GenericDevice {
  public:
    GenericDevice ();

    void initialise (); 
    Status get_status () const;

    const std::string& get_manufacturer () const { return m_manufacturer; }
    int get_product_number () const { return m_product_number; }
    int get_serial_number () const { return m_serial_number; }
    int get_firmware_version () const { return m_firmware_version; }
    int get_last_calibration_date () const { return m_last_calibration; }

  private:
    std::string m_manufacturer;
    int m_product_number, m_serial_number;
    int m_firmware_version;
    int m_last_calibration; // YYYYMMDD format;
};



class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    void initialise ();   // <- but GenericDevice also provides this method!

    double get_current_heart_rate () const;
    bool is_critical() const { return get_current_heart_rate() < m_critical_threshold; }
  
  private:
    // store the times of the last 10 beats, from which beats per minute can be computed:
    std::array<double,10> m_beat_times;   
    // the threshold below which an alarm should sound:
    const double m_critical_threshold = 40.0;
};
```

In the above example, the `initialise()` method is defined both in the `GenericDevice` base class, *and* in the `HeartRateMonitor` derived class. This is allowed in C++, and allows the derived class to *hide* the base class's version. When the method is invoked on an object of type `GenericDevice`, the base class's version of the `initialise()` method is used. But when the method is invoked on an object of type `HeartRateMonitor`, the derived class's version is used instead. 

This is also referred to as *static binding*: the version of the method that is invoked is statically (at compile-time) determined by the *type* of the variable used to refer to the object. 

> [!NOTE]
> Declaring a method of the same name will hide the base class version even if the number and/or types of arguments differ!

<br>

> ▶️ Carrying on with the previous exercise, re-define the `describe()` methods for all the derived classes, ensuring they all report their specific parameters along with their own name. For example, the gain filter should report its name and the gain factor, e.g. 'gain (factor: 2)'. Check what difference that makes to the information reported on the terminal.
>
> *[🔍 check your answer](../tree/7A_filter_describe/examples/7A/signal_processing/) (or check the [diff](../commit/7A_filter_describe))*

<br>


## Invoking a hidden base class method

Even if the derived class hides a base class method, it is nonetheless possible for it to invoke the original base class version if necessary. This can be useful in case where the derived class needs to perform *additional* operations to the base class version. To invoke the hidden method from the base class, we need to use the [scope resolution operator](https://www.geeksforgeeks.org/scope-resolution-operator-in-c/) to specify exactly which class's method we wish to invoke. For example:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    void initialise () {
      GenericDevice::initialise();     // <- call base class version like this

      // perform additional operations as required here
    }
    
    ...
};
```
In the above example, `HeartRateMonitor` derives from `GenericDevice`, and hides its `initialise()` method. But it can nonetheless invoke its base class's version of the `initialise()` method by being more explicit about which one is to be invoked. This is done using the [scope resolution operator](https://www.geeksforgeeks.org/scope-resolution-operator-in-c/) to provide the method's full qualified name: `GenericDevice::initialise()`. 

## Function unhiding

In some cases, especially when the derived class declares a method of the same name of the base class, but with different arguments, we may want to make the base class accessible from within the derived class. It is after all permissible to have multiple overloaded methods with the same name declared in the same class (as long as they have distinct number and/or types of arguments)! 

We can do so by using the `using` declaration, as follows:
```cpp
class HeartRateMonitor : public GenericDevice {
  public:
    HeartRateMonitor ();

    // bring GenericDevice's version of get_status() into this scope:
    using GenericDevice::get_status;  

    // HeartRateMonitor's version of get_status() to query status of sub-devices:
    Status get_status (int sub_device) const;

   ...
};
```
In the above example, the `get_status()` method added in the derived `HeartRateMonitor` class would normally hide the base class's version &ndash; even though it expects different arguments. In this case, we cam use the `using` declaration to bring it back into the scope of the derived class.


# Summary

- Inheritance allows a derived class to extend a base class, inheriting all its properties and methods while adding its own specific data members or implementations.
  -  A derived class is declared using a colon and an access specifier (e.g., `class Derived : public Base`). This makes the derived class a "realisation" of the base class that can be further extended.
- This is used to model "is-a" relationship (e.g., a Heart Rate Monitor is a Generic Device), providing a consistent interface for different sub-types.
- It eliminates code duplication by defining common functionality (like serial numbers or manufacturer info) once in a base class rather than repeating it in every specific device class.
- It reduces the maintenance burden, since modifications or bug fixes made to the base class automatically apply to all derived classes, reducing the risk of errors and the long-term maintenance burden.
- Software can interact with various devices through a single generic interface, meaning the application doesn't need to know the specific details of the connected hardware to function.


