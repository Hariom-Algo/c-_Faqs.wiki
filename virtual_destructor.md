1. Destructors can be declared virtual
2. Like regular member functions virtual destructor ensures that most derived version is called
3. Also like member functions virtual destructor comes into play if you access an object via a pointer to a base class (in this class deleting it)
4. if a base class destructor is virtual so is the automatically created derived class destructor  
5. Always define a virtual destructor if you have virtual functions 
6. Follow the rule of zero - if you must define the destructor , define the rest of special member function as well  (Do not need to do the same in derived class)
7.Avoid manual memory management 

```
virtual ~Base() =default;
Base (const Base &) = default;
Base (Base &&) = default;
Base& operator=(const Base&) = default;
Base& operator=(const Base&&) = default;   

```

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