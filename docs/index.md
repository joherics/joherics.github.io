#  Home

This is my collection of of useful material that I tend to revisit. Here you
can find interesting stuff related to

It is very much a work in progress!




## About Me
I did my undergraduate in Engineering Physics at KTH, Stockholm, but spent most of my time
doing mathematics. Then I worked as a research engineer for 2 years
developing indoor positioning systems. I've also worked with optimization and testing of simulation
software. Currently I'm finishing two master's degrees in:

* Pure Mathematics - Specializing in Analysis, PDEs and Probability Theory. Writing my theses on Large Deviations.
* Computer Science - Specializing in High Performance Computing.

Have a look at some of my projects and texts below if you want if you want to get a sense of what I like.


### Mathematics

[:fontawesome-solid-file-pdf: **Regularity of semilinear elliptic partial differential equations with critical Sobolev exponents**](https://www.diva-portal.org/smash/get/diva2:1334760/FULLTEXT01.pdf) (B.Sc. thesis)  
Proves existence and \(C^2\) regularity for a class of semilinear elliptic PDEs in
Sobolev spaces.


[:fontawesome-solid-file-pdf: **Weak Solutions of PDEs**](documents/weak_solutions_of_pdes.pdf)  
A motivation/introduction to weak solutions of partial differential equations, only neccessary
background is basic real analysis and knowledge of Hilbert spaces.



[:fontawesome-solid-file-pdf: **Topological Dynamics notes**](documents/Topological_Dynamics_Van_der_Waerden.pdf)  
Notes written for a lecture I gave on topological dynamics and
[Van der Waerden's Theorem](https://en.wikipedia.org/wiki/Van_der_Waerden%27s_theorem)
in a PhD course. They are a trimmed down version of some lecture notes posted by Terrence
Tao on his [blog](https://terrytao.wordpress.com/category/teaching/254a-ergodic-theory/)


### Scientific Computing & Code Projects

:fontawesome-solid-microchip: **Gamma Random Variable generation on GPUs using CUDA**  
Currently working on efficiently generating gamma random variates on GPUs. This includes
efficient implementation of rejection algorithms.

[:fontawesome-solid-file-pdf: **Computation of Vietoris-Rips Persistence Barcodes A Performance Study**](documents/project_course_hpc_persistent_homology.pdf) ([:fontawesome-solid-file-pdf: slides](documents/project_course_hpc_persistent_homology_slides.pdf)) Performance study of a parallel lock-free algorithm for computating Vietoris-Rips peristent homology barcodes.


[:simple-github: **cLoxpp**](https://github.com/wertysas/cloxpp)
**A Compiler and Virtual Machine, for the lox programming language**  
Based on the later chapters of the book [Crafting Interpreters](https://craftinginterpreters.com/) by Robert
Nystrom. However written entirely in modern C++ instead of C.
Also adds functionality not covered by Nystrom, including:

* Extended bytecode, which yields increased performance and adds support for compiling more constants.

* Custom Memory Manager with custom allocator support (I have played around with object pools for common object sizes).

* A minimal standard libary providing C++ implementations of list, array, and dictionary classes.

[:simple-github: **TSP2PY**](https://github.com/wertysas/TSP2PY)  
A test runner for all symmetric Travelling Salesman Problems from TSPLIB written
in python. A CLI for measuring how many % within the optimal path of the problem
the solution of the provided executable is.


### Primary Interests

**Mathematics**  
Probability Theory, especially Large Deviations and
its applications to Stochastic Simulations and rare events. PDEs, existence
and regularity of weak solutions.

**Monte Carlo Methods & Random Number Generation**  
I've developed Monte Carlo algorithms and 


My interest comes from using pseudo random number generators
(prngs) in much of the software I have developed. There are intricacies hidden when
working with prngs, especially in multithreaded and gpu settings if one wants reproducible
results from the software.

**Scientific Computing & Parallell Programming**  
I have experience with CUDA, OpenMP and MPI and have programmed code which
ran on multiple nodes in clusters. I also have some experience with more traditional
threading and concurrency models in C++, Kotlin, and Java.

**Compilers**  


**AI and Machine Learning**  
It's just applied Math and CS! But you gotta have some AI-related buzzwords on
you site! (right?). LLMs, Generative AI, etc.

