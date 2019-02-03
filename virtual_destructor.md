1. Destructors can be declared virtual
2. Like regular member functions virtual destructor ensures that most derived version is called
3. Also like member functions virtual destructor comes into play if you access an object via a pointer to a base class (in this class deleting it)
4. if a base class destructor is virtual so is the automatically created derived class destructor  

```
#include <iostream>

class Base
{
public:
    virtual ~Base()
    {
        std::cout<<"Base class destructor"<<"\n";
    }
};

class Derived : public Base
{
public:
    ~Derived()
    {
        std::cout<<"Derived class destructor"<<"\n";
    }
};
int main()
{
    Base *b = new Derived();
    delete b;
    
    Derived *d = new Derived();
    delete d;
}
```