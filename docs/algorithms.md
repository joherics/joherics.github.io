---
title: CS & Compilers
---

## Compilers

## General Resources
[Algorithms for modern hardware](https://en.algorithmica.org/hpc/) is an amazing online book
on algorithms and data structures from the view point of modern architectures.
It's one of few texts I've found which actually goes into detail about how to design
algorithms with respect to memory hierarchies, modern compilers.

[Algorithms for Competitive Programming](https://cp-algorithms.com)


[The Design of Approximation Algorithms](https://www.designofapproxalgs.com)

[Streaming Algorithgms](https://www.cs.dartmouth.edu/~ac/Teach/CS35-Spring20/Notes/lecnotes.pdf)


## Data Structures

### Hash Tables

#### Articles and Blog Posts

A series of posts by Malte Skarupke on different Hash Table implementations. He also held a talk at c++now 2018 (see link below)

* [:octicons-file-16: Fibonacci Hashing: The Optimization that the World Forgot (or: a Better Alternative to Integer Modulo)](https://probablydance.com/2018/05/28/a-new-fast-hash-table-in-response-to-googles-new-fast-hash-table/)

#### Videos

* [:simple-youtube: You Can Do Better than std::unordered_map: New Improvements to Hash Table Performance](https://www.youtube.com/watch?v=M2fKMP47slQ)
C++Now 2018 talk by Malte Skarupke comaping different Hash Table implementations (see blog posts above as well).

* [:simple-youtube: Implementing Understandable World Class Hash Tables in C++](https://youtu.be/IMnbytvHCjM)  CppCon 2022 talk on implementing a
high quality Robin Hood hash table.

* [:simple-youtube: Hash Tables ](https://www.youtube.com/watch?v=9yUlSabzVwQ) Video Lecture on hash tables (more of a theoretical nature).

#### Books
Unfortunately I've read many books which takes very theoretical approach to the subject, but that
doesn't help when one wants to implement a good Hash Table (and this is coming from a pure mathematician!).



## Memory Management

### Memory Allocators

#### Articles and Blog Posts :material-newspaper-variant-outline:

There are a lot of good material in this are by Emery Berger Professor at UMass Amherst I'd recommend
looking at his [personal webpage :material-web:](https://emeryberger.com/). I especially recommend
the following papers:

* [:fontawesome-solid-file-pdf: Policy-Based Memory Allocation](https://raw.githubusercontent.com/emeryberger/Heap-Layers/master/cuj-2005-12.pdf)

* [:fontawesome-solid-file-pdf: Compsing High-Performance Memory Allocators](https://people.cs.umass.edu/~emery/pubs/berger-pldi2001.pdf)

* [:fontawesome-solid-file-pdf: Reconsidering Custom Memory Allocation](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf)

The HeapLayer code can be foun on in the github repo [:simple-github: emeryberger/Heap-Layers](https://github.com/emeryberger/Heap-Layers)


I would suggest looking at Howard Hinnants [:simple-github: short_alloc.h](https://github.com/HowardHinnant/HowardHinnant.github.io/blob/master/short_alloc.h)
and also his [:material-web: Allocator Boilerplate](https://howardhinnant.github.io/allocator_boilerplate.html) page which contains the skeleton for
a C++11 standard compliant allocator. Note! However that C++17 allocator reduces this even further.

Article series on the website [gingerBill](http://www.gingerbill.org). Nice articles covering the most commonly used allocation strategies, code in C.

* [:octicons-file-16: Part 1 Overview/Background](http://www.gingerbill.org/article/2019/02/01/memory-allocation-strategies-001/)
* [:octicons-file-16: Part 2 Linear/Arena Allocators](http://www.gingerbill.org/article/2019/02/08/memory-allocation-strategies-002/)
* [:octicons-file-16: Part 3 Stack Allocators](http://www.gingerbill.org/article/2019/02/15/memory-allocation-strategies-003/)
* [:octicons-file-16: Part 4 Pool Allocators](http://www.gingerbill.org/article/2019/02/16/memory-allocation-strategies-004/)
* [:octicons-file-16: Part 5 Free List Allocators](http://www.gingerbill.org/article/2021/11/30/memory-allocation-strategies-005/)
* [:octicons-file-16: Part 6 Buddy Allocators](http://www.gingerbill.org/article/2021/12/02/memory-allocation-strategies-006/)

#### Videos :material-video:
* [:simple-youtube: std::allocator...](https://www.youtube.com/watch?v=LIb3L4vKZ7U&t=3366s) CppCon talk by Andrei Alexandrescu on allocators and flaws in the design of the std::allocator.
* [:simple-youtube: Practical Memory Pool Based Allocators For Modern C++ ](https://www.youtube.com/watch?v=l14Zkx5OXr4&list=PLHTh1InhhwT6WV6cHjqlqPW0r0J1j3M9d&index=12) CppCon talk on memory pool based allocators.
* [:simple-youtube: How To Write a Custom Allocator](https://www.youtube.com/watch?v=kSWfushlvB8&t=2093s) CppCon talk.
* [:simple-youtube: How to implement a memory pool](https://www.youtube.com/watch?v=rk5zaKjGKOU&t=276s) Video implementing a simple memory pool in C++.

#### Books :books:
There are many books that mention custom allocators, however only a few actually do more than just scratch the surface.
Here are three books which treats allocators somewhat in depth.

* Chapter 7 of [The Garbage Garbage Collection Handbook :book:](https://gchandbook.org/) treats allocators and allocation
strategies and provides plenty of algorithms in pseudocode and additional references.

* Chapter 6 of [Game Engine Architecture :book:](https://www.gameenginebook.com/index.html) also goes through

* Chapter 4 of [Modern C++ Design :book:](https://learning.oreilly.com/library/view/modern-c-design/0201704315/) builds a custom allocator in C++. **NOTE: Andrei prefers another approach to compose custom allocators as in Heap Layer this is mentioned in the Policy Design ... paper.**
However the specific ideas for how to write a small object allocator are still valid.


## TSP

[Helsgaun's website](http://webhotel4.ruc.dk/~keld/)

[TSP blog](http://tsp-basics.blogspot.com/2017/02/basics-of-local-optimization-in.html)

[TSPLIB](http://elib.zib.de/pub/mp-testdata/tsp/tsplib/tsplib.html)
