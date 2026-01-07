
### Use of 1D Arrays
```cpp
#include <iostream>

using namespace std;
int main()
{
    const int size=5; //size needs to be a const! 
    int myArray[size]={7,8,9,10,11};

    cout<<"For loop"<<endl;
    for (int i=0;i<5;i++)
        cout<<"Element in position "<<i<<" = "<<myArray[i]<<endl;
    cout<<endl;

	cout<<"Loop using range"<<endl;
    for (int value:myArray)
        cout<<value<<' ';
    cout<<endl;

    return 0;
}

```

### Use of 2D Arrays

```cpp
#include <iostream>
using namespace std;

int main() {
  
  const int rows=3;
  const int columns=3;
  int matrix[rows][columns];
  
  for (int i = 0;i<rows;i++)
    for (int j = 0;j<columns;j++)
        matrix[i][j]=i*columns+j+1;
    
  for (auto& row : matrix)
  {  for (int element : row)
        cout<<element<<" ";
    cout<<endl;
  }
  
  return 0;
}
```

### Use of pointers

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 42;
    int* ptr = &x;

    cout << "x:   " << x   << endl;  // value stored in x
    cout << "ptr: " << ptr << endl;  // address of x
    cout << "*ptr:" << *ptr << endl; // value at that address (42)
}
```

### Use of matrix

```cpp
double averageMatrix(const double matrix[][4], int rows)
{
    double sum = 0;

    for (int i = 0; i < rows; ++i) {
        for (int j = 0; j < 4; ++j) {
            sum += matrix[i][j];
        }
    }

    return sum/rows*4;
}
```

### Vector example

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values; //initialise an empty vector of int

    int x;

    // Prompt the user and read 3 integers
    for (int i = 0; i < 3; ++i) {
        std::cout << "Enter integer " << i + 1 << ": ";
        std::cin >> x;
        values.push_back(x);
    }

    // Compute sum and product
    int sum = 0;
    int product = 1;

    for (int v : values) {
        sum += v;
        product *= v;
    }

    // Report results
    std::cout << "Number of elements: " << values.size() <<std::endl;
    std::cout << "Sum: " << sum << std::endl;
    std::cout << "Product: " << product << std::endl;

    return 0;
}
```

### Vector as paramter
```cpp
#include <iostream>
#include <vector>

// Function that computes and returns the mean value of a vector of integers
double mean(const std::vector<int>& v)
{
    int sum = 0;

    for (int x : v) {
        sum += x;
    }

    return static_cast<double>(sum) / v.size();
}

int main()
{
    // Declare and initialise the vector
    std::vector<int> data = {1, 2, 3, 4};

    // Compute the mean
    double result = mean(data);

    // Print the result
    std::cout << "Mean value: " << result << std::endl;

    return 0;
}
```


### Array example

```cpp
#include <iostream>
#include <array>

// Function that computes and returns the maximum value of a std::array<int, 5>
int maxValue(const std::array<int, 5>& arr)
{
    int max = arr[0];

    for (int x : arr) {
        if (x > max) {
            max = x;
        }
    }

    return max;
}

int main()
{
    // Declare and initialise the array
    std::array<int, 5> data = {1, 2, 3, 4, 5};

    // Compute the maximum value
    int result = maxValue(data);

    // Print the result
    std::cout << "Maximum value: " << result << std::endl;

    return 0;
}
```

### Loop for Vector
```cpp
#include <iostream>
#include <vector>

// Function that prompts the user for the size and elements of the vector
std::vector<int> readVector()
{
    std::vector<int> v;
    int n;
    int value;

    std::cout << "Enter the size of the vector: ";
    std::cin >> n;

    for (int i = 0; i < n; ++i) {
        std::cout << "Enter element " << i << ": ";
        std::cin >> value;
        v.push_back(value);
    }

    return v;
}

// Function that returns the product of the elements of a vector
int product(const std::vector<int>& v)
{
    int prod = 1;
    // Range-based loop: only values are needed
    for (int x : v) {
        prod *= x;
    }
    return prod;
}

// Function that returns the index of the minimum element
int indexOfMin(const std::vector<int>& v)
{
    int minIndex = 0;
    // Classic for loop: index access is required
    for (int i = 1; i < v.size(); ++i) {
        if (v[i] < v[minIndex]) {
            minIndex = i;
        }
    }

    return minIndex;
}

int main()
{
    // Create the vector using the input function
    std::vector<int> data = readVector();

    // Compute product and index of minimum
    int prod = product(data);
    int minIdx = indexOfMin(data);

    // Print results
    std::cout << "Product of elements: " << prod << std::endl;
    std::cout << "Index of minimum element: " << minIdx << std::endl;

    return 0;
}

```

### String Initialization
```cpp

#include <iostream>
#include <string>

int main()
{
    std::string name = "MyName";

    std::cout << "Hello " << name << "!" << std::endl;

    return 0;
}

```

### String length
```cpp
#include <iostream>
#include <string>

int main()
{
    std::string name;

    // Prompt the user
    std::cout << "Enter a word: ";
    std::cin >> name;

    // Print the message using a single std::cout statement
    std::cout << "The word \"" << name << "\" contains "
              << name.size() << " characters." << std::endl;

    return 0;
}
```

### String example
```cpp
#include <iostream>
#include <string>

int main()
{
    std::string filename;

    // Prompt the user
    std::cout << "Enter a filename: ";
    std::cin >> filename;

    // Check if the filename ends with ".txt"
    if (filename.size() >= 4 &&
        filename.substr(filename.size() - 4) == ".txt") {

        // Remove the ".txt" suffix
        std::string baseName = filename.substr(0, filename.size() - 4);
        std::cout << "Filename without extension: " << baseName << std::endl;
    }
    else {
        std::cout << "The filename does not end with .txt" << std::endl;
    }

    return 0;
}

```
### Non Modifying Algorithms)
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <string>

// Function to read integers until 'q' is entered
std::vector<int> readVector()
{
    std::vector<int> v;
    std::string input;

    std::cout << "Enter integer values (press 'q' to stop):" << std::endl;

    while (true) {
        std::cout << "> ";
        std::cin >> input;

        if (input == "q") {
            break;
        }

        v.push_back(std::stoi(input));
    }

    return v;
}

// Function to count how many times a value appears
int countValue(const std::vector<int>& v, int value)
{
    return std::count(v.begin(), v.end(), value);
}

// Function to find the index of the first occurrence of a value
// Returns -1 if the value is not found
int findIndex(const std::vector<int>& v, int value)
{
    int index = 0;

    for (auto it = v.begin(); it != v.end(); ++it) {
        if (*it == value) {
            return index;
        }
        ++index;
    }

    return -1;  // not found
}

int main()
{
    // Read values into the vector
    std::vector<int> data = readVector();

    // Count how many times 4 appears
    int count4 = countValue(data, 4);
    std::cout << "The value 4 appears " << count4 << " times." << std::endl;

    // Search for the first occurrence of 7
    int index7 = findIndex(data, 7);

    if (index7 != -1) {
        std::cout << "The value 7 was found at index " << index7 << "." << std::endl;
    } else {
        std::cout << "The value 7 was not found in the vector." << std::endl;
    }

    return 0;
}