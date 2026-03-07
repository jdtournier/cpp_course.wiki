[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# ⚠️ UNDER CONSTRUCTION ⚠️

---

---


## Run-time or *dynamic* polymorphism

In this form, a common interface is defined in the C++ code, and *also* in the generated binary code. The compiler implements the necessary machinery to ensure that the program can work with any object that provides the expected interface, but cannot make assumptions regarding which specific subtype might be provided at any point in time while running.

The decision as to which specific implementation is to be used is therefore made while the program is running: dynamically, at run-time.

In C++, runtime polymorphism is typically achieved using [inheritance and virtual functions](https://www.learncpp.com/cpp-tutorial/virtual-functions/).

We define a *base class* to specify the expected *interface*
- we specify which methods (behaviours) can be [overridden](https://www.geeksforgeeks.org/function-overriding-in-cpp/) using the `virtual` keyword

We can then define *derived classes* that [inherit](https://www.geeksforgeeks.org/inheritance-in-c/) from the *base class*. 
- they will provide the interface specified in the base class
- but can also extend it with additional methods & behaviours specific to their role
- they can also [override](https://www.geeksforgeeks.org/function-overriding-in-cpp/) any methods marked `virtual` and provide their own *implementation*
  - note: methods denoted as [pure virtual](https://www.geeksforgeeks.org/pure-virtual-functions-and-abstract-classes/) in the base class *must* be [overridden](https://www.geeksforgeeks.org/function-overriding-in-cpp/) in the derived class

Which implementation to invoke will be determined at runtime, at the point of use, based on the specific *type* of the object being handled at that time
- The compiler knows all derived classes provide the interface specified in the base class, so can generate code to process any object of type base, and that code can then also be used with any derived types 
- For this to work, we have to use references, pointers or iterators that are declared to refer to objects of base class types, but actually refer to *instances* of derived type.


# Run-time polymorphism

For example, let's design a class to represent a generic *numerical problem*
- i.e. any problem that can be expressed as a function of a *parameter vector*, and for which a *cost* can be computed
- the solution is the *parameter vector* that minimises the *cost*

```
class ProblemBase {
  public:
    virtual int size () const = 0;
    virtual double eval (const std::vector<double>& x) const = 0;
};
```

We can then write a function to minimise any problem defined in this way:
```cpp
std::vector<double> minimise (const ProblemBase& problem);
```
which could use some suitable [optimisation algorithm](https://en.wikipedia.org/wiki/Category:Optimization_algorithms_and_methods) to identify and return the optimal parameter vector.

One such problem might be to fit an exponential:
$$
S = x_0 \exp (x_1 t)
$$
to a set of measurements of acquired at various times.
![exponential fitting](images/exponential_fitting.png)

The task is to identify the parameters of the curve that minimise the sum of squared differences between the fitted curve and the measurements. 

We can then represent our exponential fitting problem by deriving from `ProblemBase`:
```cpp
class Exponential : public ProblemBase {
  public:
    Exponential (const std::vector<double>& measurements, 
                 const std::vector<double>& timepoints) :
       m (measurements), t (timepoints) { } 
    int size () const override { return 2; }
    double eval (const std::vector<double>& x) const override {
      double cost = 0.0;
      for (int n = 0; n < m.size(); n++) {
        double diff = x[0] * std::exp (x[1]*t[n]) - m[n];
        cost += diff*diff;
      }
      return cost;
    }
  private: 
    std::vector<double> m, t;
};
```

The problem is characterised by 2 parameters: the amplitude and decay rate
$$
S = x_0 \exp (x_1 t)
$$

The `eval()` call evaluates the goodness of fit: the sum of squares difference between measurements *m<sub>n</sub>* at specified times *t<sub>n</sub>* and corresponding predictions from the exponential model parameterised by amplitude *x*<sub>0</sub> and exponent *x*<sub>1</sub>:
$$
\phi = \sum_n (x_0 \exp (x_1 t_n) - m_n)^2
$$

We can provide the measurements and their corresponding time points in the constructor.

Similarly, we could use this approach to solve any other problem of interest that can be expressed as a cost that depends on a vector of parameters.

- the placement of sensors to optimise sensitivity to a signal of interest
- optimising the parameters of a machine learning algorithm
- finding the transformation that best aligns two images
- ...

[Runtime polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/) is useful when the system needs to interact with a generic type of object, but the specific type cannot be known at runtime, or may change at runtime.
- the base class can be used to specify the *interface*
- derived classes can provide specific implementations suitable for each sub-type



