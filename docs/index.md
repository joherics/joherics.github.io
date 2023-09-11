#  Home

This is my collection of of useful material that I tend to revisit. It's simply a connection
of random bits related to:

* [Mathematics](math.md)

* [Scientific and High Performance Computing](computing.md)

* [C++ and CUDA](cpp.md)



## About me

I did my undergraduate in Engineering Physics at KTH, Stockholm. Then I worked as a research engineer for 2 years. Currently I'm finishing two master's degrees in:

* Pure Mathematics - Specializing in Analysis, PDEs and Probability Theory. Writing my theses on Large Deviations.

* Computer Science - Specializing in High Performance Computing. Writing my theses on Random Number Generation on GPUs.

For more details see my [about page](about.md)



## Current projects


### Importance Sampling and Large Deviations



### cloxpp - A Lox compiler/interpreter/bytecode VM written in C++



### Random Number Generation for Heterogeneous Computing
Random number generation, and random variates is a key component in monte carlo methods,
numerical algorithms,
and many simulation algorithms.
There are interesting questions in this topic both from
a mathematical perspective, with regards to testing of RNGs, but also when it computes
to computing. Especially on accelerators, where methods previously discarded as
slow are faster on GPUs than the state of the art methods for CPUs. An example of
this can be found in chapter 37 of Nvidia's [GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-37-efficient-random-number-generation-and-application).

I'm looking at RNGs from two perspectives. The first one is concerned with the performance of
generators and random deviates, on GPUs. The second is about the look ahead possibilites in
generators and how to split up generators between threads and even machines in a way that
can be reproduced on a different system. Doing so may even lead to worse performance, but I think it's a very important from a reproducibility perspective, which sometimes tend to be forgotten today.

