1.Be aware if you are passing objects in an inheritance hierarchy around by value
2.Be extremely careful when creating containers of base class object
```
#include <iostream>

struct Base
{
    int j =1;
    Base (const Base&)
    {
        std::cout<<"Copy is called"<<"\n";
    }
    Base()
    {
        std::cout<<"Base contructed"<<"\n";
    }
};

struct Derived : Base
{
    int i = 0;
    Derived()
    {
        std::cout<<"Derived contructed"<<"\n";
    }
};

int main()
{
    // its like calling base b(Derived);
    Base b = Derived();
    
    //Cannot call as derived information is sliced
    
    //std::cout<<b.i<<"\n";
    std::cout<<b.j<<"\n";
}
```
3.Overloading in derived class hides the base function

```
base

add(int a, int b)

derived
add(double a, double b)
```