Calling base class constructor from derived class constructor

```

#include <iostream>

struct Base
{
    int m_i;
    Base(const int i): m_i(i) {std::cout<<"Base class constructor"<<"\n";}
    Base() = default;
    void do_something()
    {
        m_i+=2;
    }
    ~Base()
    {
        std::cout<<"Base class destructor"<<"\n";
    }
};
struct Derived:Base
{
    Derived():Base(5)
    {std::cout<<"Derived class constructor"<<"\n";}
    void do_something_else(){++m_i;}
    
    ~Derived()
    {
        std::cout<<"derived class destructor"<<"\n";
    }
};
int main()
{
    Derived d;
    d.do_something();
    d.do_something_else();
    std::cout<<d.m_i;
    return 0;
}
```