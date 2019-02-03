1. Friend function or class has access to everything 
private public and protected
2.Friendship is not inherited and nor it is transitive

```
//
//  friend.cpp
//  Excerice_11
//
//  Created by Hariom Singh on 2/2/19.
//  Copyright © 2019 Hariom Singh. All rights reserved.
//

#include<iostream>

class Base
{
private :
    int i=0;
public:
    int j=1;
protected:
    int k=2;
};

class Derived:public Base
{
    friend int  main();
private :
    int l=3;
public:
    int m=4;
protected:
    int n=5;
};

class Derived1:protected Base
{
    friend int  main();
    private :
    int l=3;
public:
    int m=4;
protected:
    int n=5;
};

class Derived2:private Base
{
    friend int  main();
    private :
    int l=3;
public:
    int m=4;
protected:
    int n=5;
};


int main()
{
    Derived d;
    //i is private member of base class
    //std::cout<<d.i<<"\n";
    std::cout<<d.j<<"\n";
    std::cout<<d.k<<"\n";
    std::cout<<d.l<<"\n";
    std::cout<<d.m<<"\n";
    std::cout<<d.n<<"\n";

    Derived d1;
    //i is private member of base class
    //std::cout<<d.i<<"\n";
    std::cout<<d1.j<<"\n";
    std::cout<<d1.k<<"\n";
    std::cout<<d1.l<<"\n";
    std::cout<<d1.m<<"\n";
    std::cout<<d1.n<<"\n";
 
    Derived d2;
    //i is private member of base class
    //std::cout<<d.i<<"\n";
    std::cout<<d2.j<<"\n";
    std::cout<<d2.k<<"\n";
    std::cout<<d2.l<<"\n";
    std::cout<<d2.m<<"\n";
    std::cout<<d2.n<<"\n";
    return 0;
}
```