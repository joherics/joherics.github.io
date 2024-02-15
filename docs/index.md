#  Home

Welcome! here you may find something interesting related to math, scientific computing, C++, or  compilers.

I'm in the process of adding some more of my projects and links to articles and resources by others
which I found useful and interesting.
**It is very much a work in progress!**




## About Me
I did my undergraduate in Engineering Physics at KTH, Stockholm, but spent most of my time
doing mathematics. Then I worked as a research engineer for 2 years
developing indoor positioning systems. I've also worked with optimization and testing of simulation
software. Currently I'm finishing two master's degrees in:

* Pure Mathematics - Specializing in Analysis, PDEs and Probability Theory. Writing my theses on Large Deviations.
* Computer Science - Specializing in High Performance Computing.

Lately I've also dabbled in compiler theory and implementation.
Have a look at some of my projects and texts below if you want if you want to get a sense of what I like.

When I'm not doing math or programming I enjoy being outdoors, especially in the mountains
climbing and skiing. I love everything composed by Bach and Beethoven and have played the piano since I was five.
Every now and then I play a game of DotA and used to be an immortal
player (top 1%).

### Mathematics

[:fontawesome-solid-file-pdf: **Regularity of semilinear elliptic partial differential equations with critical Sobolev exponents**](https://www.diva-portal.org/smash/get/diva2:1334760/FULLTEXT01.pdf) (B.Sc. thesis)  
Proves existence for a class of semilinear elliptic PDEs in Sobolev spaces.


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


### Primary Interests
I love working on problems where I can combine my knowledge in mathematics and computing to write/improve scientific sofware. But I also have an interest in pure matehmatics. My primary areas of interest are:

**Mathematics**  
Probability Theory, especially Large Deviations and
its applications to Stochastic Simulations and rare events. PDEs, existence
and regularity of weak solutions.

**Monte Carlo Methods & Random Number Generation**  
Esepcially Sequential Monte Carlo and filtering applications.
Interested in PRNGs especially for multithreaded and gpu settings,
both from reproducibility and performance perspective.

**Scientific Computing & Parallell Programming**  
Optimization of scientific software and parallell algorithms.

**Compilers**  
Compilers, virtual machines, memory allocation and GC strategies.
