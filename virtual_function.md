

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