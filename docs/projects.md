---
title: Projects
---

## Mathematics

### Large Deviations, Rare Events, and Required Bounds in Importance Sampling
I'm currently writing my master's thesis in mathematics. The main objective of study in this project is importance sampling and effective bounds to limit the sample size required. The work is based on results from the
two articles

- [:simple-arxiv: Large deviations for weighted empirical measures arising in importance sampling](https://arxiv.org/abs/1210.2251)

- [:simple-arxiv: The sample size required in importance sampling](https://arxiv.org/abs/1511.01437)

### [:fontawesome-solid-file-pdf: Regularity of semilinear elliptic partial differential equations with critical Sobolev exponents ](https://www.diva-portal.org/smash/get/diva2:1334760/FULLTEXT01.pdf)

My bachelor's thesis (in pure mathematics) on the topic of weak solutions of semilinear elliptic
partial differential equations and their regularity properties. The main result is the following
theorem.

Let $\Omega$ be of class $C^2$, $v:\Omega \to \mathbb{R}$, and $\mathbf{B}(x,v):\Omega\times\mathbb{R} \to \mathbb{R}$. If $|\mathbf{B}(x,v)| \leq |v(x)|^\gamma$, for some $\gamma < \frac{2}{n-2}$ and $g\in W^{2,2}(\Omega)$, then there exists a solution $u \in W^{1,2}(\Omega)$ to the equation

\[
\begin{equation}
\begin{aligned}
    \Delta u(x) + \mathbf{B}(x,u) \cdot \nabla u(x) &= 0, \quad x \in \Omega, \\
    u &= g, \quad x \in \partial \Omega. \\ 
\end{aligned}
\end{equation}
\]



## Code Projects

### [:simple-github: cloxpp](https://github.com/wertysas/cloxpp)
An implementation of a compiler, virtual machine, and bytecode interpreter for the lox programming
language. Based on the later chapters of the book [Crafting Interpreters](https://craftinginterpreters.com/) by Robert
Nystrom, however written entirely in modern C++ instead of C (with an object oriented design).
Furthermore several core additions have been made to the project which are not covered in the book,
including:

* Extended bytecode, which yields increased performane and adds support for compiling more constants.

* Custom Allocators for increased performance (Object pools for common object sizes).

* C++ interoperability and a standard library written using this which expoeses optimized
C++ implementations of a list/array/dictionary.


### [:fontawesome-solid-file-pdf:Computation of Vietoris-Rips Persistence Barcodes A Performance Study](documents/project_course_hpc_persistent_homology.pdf)

I looked at how one can exploit multicore parallelism to speed up persistent homology
computations on modern CPUs. By comparing the curent state of the art
sequential [:simple-github: Ripser](https://github.com/Ripser/ripser)
code for computating Vietoris-Rips peristent homology barcodes with the lock free algorithm
presented in the paper [Towards Lockfree Persistent Homology](https://dl.acm.org/doi/10.1145/3350755.3400244)



### [:simple-github: TSP2PY](https://github.com/wertysas/TSP2PY)

A test runner for all symmetric Travelling Salesman Problems from TSPLIB written
in python. A CLI for measuring how many % within the optimal path of the problem
the solution of the provided executable is.

