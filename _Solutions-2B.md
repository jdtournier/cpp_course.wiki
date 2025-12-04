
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

