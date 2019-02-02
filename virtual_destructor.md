1. Destructors can be declared virtual
2. Like regular member functions virtual destructor ensures that most derived version is called
3. Also like member functions virtual destructor comes into play if you access an object via a pointer to a base class (in this class deleting it)
4. if a base class destructor is virtual so is the automatically created derived class destructor  