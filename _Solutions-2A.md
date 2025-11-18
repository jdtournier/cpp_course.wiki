### Using functions

```cpp
#include <iostream>
#include <cmath>

const double pi = 3.141592653589793238462643;

int main() 
{
  float x;
  std::cout << "Enter value of x: ";
  std::cin >> x;

  std::cout << "result: " << std::sqrt(2.0*pi / std::abs(x)) * std::exp (2.0*std::pow (std::sin (0.1*x), 2));

  return 0;
}
```

### Function names

- `area()`<br>
  Too vague (area of what?), and clearly not an action.
- `A()`<br>
  Too short to be unambiguous (`A()` could mean any number of things:
  attenuation, absorption, acceleration, ...), as well as too vague and not an
  action.
- `calculation()`<br>
  Too vague (calculation of what?), and again, not an action.
- `do_calculation()`<br>
  Better in that it clearly describes an action, but still too vague.
- `get_area()`<br>
  Also better, but still ambiguous as to what area is being computed.
- `compute_area_of_triangle()`<br>
  Much better: this clearly states this is intended to perform an action, and
  is much more specific as to what area is being computed!


### Function to get value from user


```cpp
#include <iostream>

float get_valid_value_from_user ()
{
  while (true) {
    std::cout << "Please enter a value between 5 & 100: ";
    float value;
    std::cin >> value;
    if (value >= 5.0 && value <= 100.0)
      return value;
    std::cout << "ERROR: value is not within bounds\n";
  }
}

int main ()
{
  float value = get_valid_value_from_user();
  std::cout << "Value = " << value;

  return 0;
}
```


### Function to square input

```cpp
#include <iostream>

double pow2 (double in)
{
  return in*in;
}

int main ()
{
  double in = 12.34;
  std::cout << "pow2(" << in << ") = " << pow2(in) << "\n";

  return 0;
}
```


### Function to check for prime

```cpp
#include <iostream>

bool is_prime (int in)
{
  for (int n = 2; n < in/2; n++)
    if (in%n == 0)
      return false;
  return true;
}

int main ()
{
  int num_found = 0;
  int n = 2;

  while (num_found <= 50) {
    if (is_prime(n)) {
      num_found++;
      std::cout << n << " ";
    }
    n++;
  }
  std::cout << "\n";

  return 0;
}
```


### Function to compute sinc

```cpp
#include <iostream>
#include <cmath>

const double pi = 3.141592653589793238462643;

double sinc (double x, double a)
{
  if (x == 0)
    return 1.0;
  float t = pi*x/a;
  return std::sin (t)/t;
}

int main ()
{
  double x = 0.1, a = 2.0;
  std::cout << "sinc (" << x << ") of width " << a << " = " << sinc (x,a) << "\n";

  return 0;
}
```


### Function to report heart rate

```cpp
#include <iostream>

void report_heart_rate (double heart_rate, double threshold)
{
  std::cout << "measured heart rate: " << heart_rate << " - ";
  if (heart_rate > threshold)
    std::cout << "EXCEEDS";
  else
    std::cout << "does not exceed";
  std::cout << " user-specified threshold of " << threshold << "\n";
}

int main ()
{
  double rate = 72.0, critical_threshold = 120.0;

  report_heart_rate (rate, critical_threshold);

  return 0;
}
```




### Pass by reference

```cpp
#include <iostream>
#include <cmath>

void get_values_from_user (float& a, float &b, float& c)
{
  std::cout << "Please enter the lengths of the three sides of the triangle: ";
  std::cin >> a >> b >> c;
}

float compute_area_of_triangle (const float a, const float b, const float c)
{
  const float s = 0.5 * (a + b + c);
  return std::sqrt (s * (s-a) * (s-b) * (s-c));
}

int main ()
{
  float a, b, c;
  get_values_from_user(a, b, c);
  std::cout << "area = " << compute_area_of_triangle (a, b, c) << "\n";

  return 0;
}
```


### Function overloading

```cpp
#include <iostream>
#include <cmath>

double log_one_plus_x (const double x)
{
  double value = 0.0;
  for (int n = 1; n <= 10; n++)
    value += std::pow (-1, n+1) * std::pow (x, n) / n;
  return value;
}


double log_one_plus_x (const double x, const int nelem)
{
  double value = 0.0;
  for (int n = 1; n <= nelem; n++)
    value += std::pow (-1, n+1) * std::pow (x, n) / n;
  return value;
}


int main ()
{
  const double x = 0.1;
  std::cout << "log (1+" << x << ") = " << log_one_plus_x(x) << "\n";

  std::cout << "------------------------\n";
  std::cout << "log (1+" << x << ") for different numbers of elements:\n";
  for (int n = 1; n < 10; n++)
    std::cout << n << " elements: value = " << log_one_plus_x(x, n) << "\n";

  return 0;
}
```

### Default arguments

```cpp
#include <iostream>
#include <cmath>

double log_one_plus_x (const double x, const int nelem = 10)
{
  double value = 0.0;
  for (int n = 1; n <= nelem; n++)
    value += std::pow (-1, n+1) * std::pow (x, n) / n;
  return value;
}


int main ()
{
  const double x = 0.1;
  std::cout << "log (1+" << x << ") = " << log_one_plus_x(x) << "\n";

  std::cout << "------------------------\n";
  std::cout << "log (1+" << x << ") for different numbers of elements:\n";
  for (int n = 1; n < 10; n++)
    std::cout << n << " elements: value = " << log_one_plus_x(x, n) << "\n";

  return 0;
}
```


### Factorial using recursion

```cpp
#include <iostream>

int factorial (int n)
{
  if (n > 1)
    return n*factorial(n-1);
  else
    return n;
}

// alternatively, using the ternary operator:
// int factorial (int n) { return n>1 ? n*factorial(n-1) : n; }

int main ()
{
  int n;
  std::cout << "Enter an integer: ";
  std::cin >> n;

  std::cout << "n! = " << factorial (n) << "\n";

  return 0;
}
```

### Fibonacci using recursion

```cpp
#include <iostream>

int fibonacci (int n)
{
  if (n > 1)
    return fibonacci(n-1) + fibonacci(n-2);
  else
    return n;
}

// Alernatively, using the ternary operator:
// int fibonacci (int n) { return n>1 ? fibonacci(n-1)+fibonacci(n-2) : n; }

int main ()
{
  int nmax;
  std::cout << "Enter the number of elements to display: ";
  std::cin >> nmax;

  for (int n = 0; n < nmax; n++)
    std::cout << fibonacci (n) << " ";
  std::cout << "\n";

  return 0;
}
```


### Factorial without recursion

```cpp
#include <iostream>

int factorial (int n)
{
  int out = 1;
  for (int m=2; m <= n; m++)
    out *= m;
  return out;
}

int main ()
{
  int n;
  std::cout << "Enter an integer: ";
  std::cin >> n;

  std::cout << "n! = " << factorial (n) << "\n";

  return 0;
}
```


### Fibonacci without recursion

```cpp
#include <iostream>

int fibonacci (int n)
{
  if (n < 1)
    return n;

  int fn;
  int f1 = 1;
  int f2 = 0;

  // we keep a record of the last two numbers in the sequence
  // along with the current result:
  for (int i = 1; i < n; i++) {
    fn = f1+f2;
    f2 = f1;
    f1 = fn;
  }

  return fn;
}

int main ()
{
  int nmax;
  std::cout << "Enter the number of elements to display: ";
  std::cin >> nmax;

  for (int n = 0; n < nmax; n++)
    std::cout << fibonacci (n) << " ";
  std::cout << "\n";

  return 0;
}
```


