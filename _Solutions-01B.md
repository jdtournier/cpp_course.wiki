### Reading from standard input

```cpp
#include <iostream>

int main() 
{
  int x;
  std::cin >> x;
  std::cout << "We read the integer value " << x << "\n";

  return 0;
}
```


### Reading from standard input with prompt

```cpp
#include <iostream>

int main() 
{
  int x;
  std::cout << "Please enter an integer value: ";
  std::cin >> x;
  std::cout << "We read the integer value " << x << "\n";

  return 0;
}
```

### Reading two values from standard input

```cpp
#include <iostream>

int main()
{
  float x, y;
  std::cout << "Please enter the two floating-point values to be multiplied: ";
  std::cin >> x >> y;
  std::cout << "The product of " << x << " x " << y << " is " << x*y << "\n";

  return 0;
}
```

### Conditional operator 1

```cpp
#include <iostream>

int main()
{
  float x;
  std::cout << "Please enter the floating-point value to be tested: ";
  std::cin >> x;
  if (x > 50.0)
    std::cout << "The value entered (" << x << ") exceeds 50\n";
  else
    std::cout << "The value entered (" << x << ") does not exceed 50\n";

  return 0;
}
```


### Conditional operator 2

```cpp
#include <iostream>

int main()
{
  float x;
  std::cout << "Please enter the floating-point value to be tested: ";
  std::cin >> x;
  if (x < 0.0)
    std::cout << "ERROR: the value entered (" << x << ") is less than zero\n";
  else if (x > 50.0)
    std::cout << "The value entered (" << x << ") exceeds 50\n";
  else
    std::cout << "The value entered (" << x << ") does not exceed 50\n";

  return 0;
}
```

### BMI calculator

```cpp
#include <iostream>

int main()
{
  float w, h;
  std::cout << "Please enter your weight (in kg) and height (in meters): ";
  std::cin >> w >> h;

  if (w < 20.0 || w > 300.0 || h < 0.5 || h > 2.5)
    std::cout << "WARNING: one or both values entered are out of range\n";

  float bmi = w/(h*h);
  std::cout << "Your BMI is " << bmi << ", which falls into category: ";

  if (bmi < 18.5)
    std::cout << "underweight\n";
  else if (18.5 <= bmi && bmi < 25.0)
    std::cout << "healthy\n";
  else if (25.0 <= bmi && bmi < 30.0)
    std::cout << "overweight\n";
  else if (bmi <= 30.0)
    std::cout << "obese\n";

  return 0;
}
```

### BMI calculator with check

```cpp
#include <iostream>

int main()
{
  float w, h;
  std::cout << "Please enter your weight (in kg) and height (in meters): ";
  std::cin >> w >> h;

  if (w < 20.0 || w > 300.0 || h < 0.5 || h > 2.5) {
    std::cout << "WARNING: one or both values entered are out of range\n";
    if (w < 20.0 || w > 300.0)
      std::cout << "Value for weight (" << w << ") is outside valid range (20 → 300)\n";
    if (h < 0.5 || h > 2.5)
      std::cout << "Value for height (" << h << ") is outside valid range (0.5 → 2.5)\n";
    return 1;
  }

  float bmi = w/(h*h);
  std::cout << "Your BMI is " << bmi << ", which falls into category: ";

  if (bmi < 18.5)
    std::cout << "underweight\n";
  else if (18.5 <= bmi && bmi < 25.0)
    std::cout << "healthy\n";
  else if (25.0 <= bmi && bmi < 30.0)
    std::cout << "overweight\n";
  else if (bmi <= 30.0)
    std::cout << "obese\n";

  return 0;
}
```

### Weekday

```cpp
#include <iostream>

int main()
{
  int d;
  std::cout << "Please enter the day of the week as a digit (1→7): ";
  std::cin >> d;
  switch (d) {
    case 1: 
      std::cout << "Monday\n"; 
      break;
    case 2: 
      std::cout << "Tuesday\n"; 
      break;
    case 3: 
      std::cout << "Wednesday\n"; 
      break;
    case 4: 
      std::cout << "Thursday\n"; 
      break;
    case 5: 
      std::cout << "Friday\n"; 
      break;
    case 6: 
      std::cout << "Saturday\n"; 
      break;
    case 7: 
      std::cout << "Sunday\n"; 
      break;
   default:
      std::cout << "ERROR: invalid number\n";
      return 1;
  }

  return 0;
}
```



### Factors of 462

```cpp
#include <iostream>

int main()
{
  std::cout << "Factors of 462 are: ";

  for (int n = 2; n < 462; n++) {
    if (462%n == 0)
      std::cout << n << " ";
  }
  std::cout << "\n";

  return 0;
}
```

### Primes to 100

```cpp
#include <iostream>

int main()
{
  std::cout << "Primes to 100 are: ";

  for (int n = 2; n < 100; n++) {
    bool is_prime = true;
    for (int m = 2; m < n; m++) {
      if (n%m == 0)
        is_prime = false;
    }
    if (is_prime)
      std::cout << n << " ";
  }
  std::cout << "\n";

  return 0;
}
```


### Primes to 100 with break

```cpp
#include <iostream>

int main()
{
  std::cout << "Primes to 100 are: ";

  for (int n = 2; n < 100; n++) {
    bool is_prime = true;
    for (int m = 2; m < n; m++) {
      if (n%m == 0) {
        is_prime = false;
        break;
      }
    }
    if (is_prime)
      std::cout << n << " ";
  }
  std::cout << "\n";

  return 0;
}
```


### Solve quadratic by iteration

```cpp
#include <iostream>
#include <cmath>

int main()
{
  double xp, x = 1.0;
  int niter = 0;

  do {
    xp = x;
    x = std::sqrt (7*xp-1);
    niter++;
  } while (std::abs(x-xp) > 1.0e-12);

  std::cout << "\nValue of x = " << x << " (computed in " << niter << " iterations)\n";
  std::cout << "Verify: x² - 7x + 1 = " << x*x - 7.0*x + 1.0 << "\n";
  return 0;
}
```

### Approximate pi

```cpp
#include <iostream>
#include <cmath>

int main()
{
  double pi2_over_6 = 0.0;
  long int n = 1;

  while (1.0/(n*n) > 1.0e-15) {
    pi2_over_6 += 1.0/(n*n);
    n++;
  }

  std::cout << "\nValue of pi = " << std::sqrt(6.0*pi2_over_6) << " (computed in " << n << " iterations)\n";
  return 0;
}
```

> [!NOTE]
> We used a `long int` to store the value of *n*. What happens if we use a
> regular `int` instead? Can you understand why this happens? Refer to [the
> section about data types](Worksheet-01B#data-types), particularly their range. 

