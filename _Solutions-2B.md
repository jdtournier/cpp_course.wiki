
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