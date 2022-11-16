# Random Bits

This is my collection useful material/resources which I tend to revisit, mostly
related to mathematics, scientific computing, and algorithms. It's very much a work
in progress.


## About me

I'm currently a M.Sc. student at KTH, in Computer Science, specializing in 
Scientific Computing, as the final part of my Engineering Physics degree (Civilingenjör i Teknisk
Fysik).
I'm also M.Sc. student in Mathematics at Stockholm University.
Previously I worked for 2 years as a Research Engineer working on indoor positioning systems for mobile devices. Before that I spent most of my time studying mathematics though my formal undergraduate education
is in Engineering Physics, and I've also taken courses in Business and Economics at
Stockholm School of Economics.

I love working on problems where I can combine my knowledge in mathematics and computing
to write/improve scientific sofware. But I also have an interest in pure matehmatics.
My primary areas of interest:


* Partial Differential Equations - Mostly from a pure mathematics perspective, I've
especially worked with existence and regularity theory of elliptic PDEs in Sobolev spaces.

* Applied/Computational Statistics - Sequential Monte Carlo methods and other approximation
methods for nonlinear systems with stochastic components.
My interest in these methods started when I worked as a Research Enginner and has continued
to grow since.

* Pseudo Random Number Generation - My interest comes from using pseudo random number generators
(prngs) in much of the software I have developed. There are intricacies hidden when
working with prngs, especially in multithreaded and gpu settings if one wants reproducible
results from the software.

* Performance Engineering - I like to write fast code and perhaps the most important part
in that process is profiling! I have profiled both sequential and parallel code, on my own
machines and clusters.

* Parallel Programming - I have experience with OpenMP and MPI and have programmed code which
ran on multiple nodes in clusters. I also have some experience with more traditional
threading and concurrency models in C++, Kotlin, and Java.



## Current projects
I'm currently looking at how one can exploit multicore parallelism to speed up persistent homology
computations on modern CPUs. My starting point is the
sequential [Ripser :simple-github:](https://github.com/Ripser/ripser)
code for computation Vietoris-Rips peristent homology barcodes.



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

