[Virtual function](https://en.cppreference.com/w/cpp/language/virtual)
* Virtual specifier specifies that the non static member function is virtual and supports dynamic dispatch.
* Virtual functions are member functions whose behaviour can be overridden in derived class.
* Virtual is used to create a methods that are chosen at run time
* When a method is declared virtual, the most derived version of that method is executed at runtime
* This incurs extra run time cost
* If a signature of derived class matches the signature of a member in a base class , the derived method is automatically virtual 

```
//
//  virtual.cpp
//  Excerice_11
//
//  Created by Hariom Singh on 1/11/19.
//  Copyright © 2019 Hariom Singh. All rights reserved.
//

# include<iostream>
#include<string>

struct Base
{
     virtual std::string get() const
    {
        return "Base";
    }
};

struct Derived : Base
{
    std::string get() const
    {
        return "Derived";
    }
};

std::string get(const Base &b)
{
    return b.get();
}

int main()
{
    Base b;
    std::cout<<b.get()<<"\n";
    Derived d;
    std::cout<<d.get()<<"\n";
    std::cout<<get(d)<<"\n";
    std::cout<<get(b)<<"\n";
    return 0;
}

```