[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# ⚠️ UNDER CONSTRUCTION ⚠️

---

---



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

> ▶️ TODO: example of one or two template type parameters 

<br>

> ▶️ TODO: extend Matrix class with template type parameter 

<br>

> ▶️ TODO: extend Image class with template type parameter 

<br>


## Template non-type parameters

As we saw with functions, it is also possible to declare non-type template parameters, which can be used to specify some compile-time constant specific to the particular instance of the class we wish to use. 

To illustrate this, let's come back to our `Vector3D` class, and consider a situation where we actually only need a 2D vector. Or maybe we need to store higher-dimensional data (position + time, for example). We could copy & paste the `Vector3D` class, call it `Vector2D`, and make the necessary changes to convert it to a 2D class. And we could do the same for a `Vector4D` class, etc. However, these would essentially be identical to the original `Vector3D` class, with very minimal differences. 

Instead, we can declare the dimensionality of our `Vector` class as *non-type* template argument, like this:
```cpp
template <typename X, int D> class Vector {
  public:
    Vector() : m_data({ 0.0, 0.0, 0.0 }) { }

    X& operator[] (int n) { return m_data[n]; }
    const X& operator[] (int n) const { return m_data[n]; }

  private:
    std::array<X,D> m_data;
};
```
Note that the only changes we made to the above code is the addition of `int D` within the template argument specifier, and using `D` as the size argument for the `std::array`. 

We can then use our `Vector` class to set up a 2D vector as follows:
```cpp
...
Vector<double,2> pos;
...
```
You will immediately notice that this is the exact syntax we have been using to declared objects of type `std::array` throughout this module &ndash; again, that is indeed exactly how the `std::array` class is itself implemented!


<br>

> ▶️ TODO: modify the Matrix class to have arbitrary size (while remaining square)

<br>

> ▶️ TODO: modify the Matrix class to have arbitrary size (allowing non-square)

<br>


# Summary

- Template programming can be used to declare *generic* classes.
  - This allows the type of some members to be specified at the point of use (when the object is instantiated or declared).
- A template class is declared by inserting the template declaration prefix before the `class` keyword.
  - Template *type* and/or *non-type* parameters are provided within this prefix, and can then be used in the class definition.


