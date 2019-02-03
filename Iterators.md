Iterators are themselves object that allow traversing the containers to access , modify, and manipulate the data stored in the container.

1.Input iterators
2.Output iterators
3.Forward iterators
4.Bi-directional iterators
5.Random Access iterators 

# Input Iterators
1. It is used to read from the pointed element
2. It is valid for single-time navigation, and once it reaches the end of the container, the iterator will be invalidated
3. It supports pre- and post-increment operators
4. It does not support decrement operators
5. It supports dereferencing
6. It supports the == and != operators to compare with the other iterators
7. The istream_iterator iterator is an input iterator
8. All the containers support this iterator

# Output iterators
* It is used to modify the pointed element
* It is valid for single-time navigation, and once it reaches the end of the container, the iterator will be invalidated
* It supports pre- and post-increment operators
* It does not support decrement operators
* It supports dereferencing
* It doesn't support the == and != operators
* The ostream_iterator, back_inserter, front_inserter iterators are examples of output iterators
* All the containers support this iterator

# 3.Forward iterators
* It supports the input iterator and output iterator functionalities
* It allows multi-pass navigation
* It supports pre-increment and post-increment operators
* It supports dereferencing
* The forward_list container supports forward iterators

# 4.Bi-directional iterators
* It is a forward iterator that supports navigation in both directions
* It allows multi-pass navigation
* It supports pre-increment and post-increment operators
* It supports pre-decrement and post-decrement operators
* It supports dereferencing
* It supports the [] operator
* The list, set, map, multiset, and multimap containers support bidirectional iterators

# 5.Random Access iterators 
* Elements can be accessed using an arbitrary offset position
* It supports pre-increment and post-increment operators
* It supports pre-decrement and post-decrement operators
* It supports dereferencing
* It is the most functionally complete iterator, as it supports all the functionalities of the other types of iterators listed previously
* The array, vector, and deque containers support random-access iterators
* A container that supports random access will naturally support bidirectional and other types of iterators
