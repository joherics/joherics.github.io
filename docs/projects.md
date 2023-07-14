---
title: Projects
---

# Current Projects

## cloxpp
An implementation of a compiler, virtual machine, and bytecode interpreter for the lox programming
language. Based on the later chapters of the book [Crafting Interpreters](https://craftinginterpreters.com/) by Robert
Nystrom, however written entirely in modern C++ instead of C (with an object oriented design).
Furthermore several core additions have been made to the project which are not covered in the book,
including:

* Extended bytecode, which yields increased performane and adds support for compiling more constants.

* Custom Allocators for increased performance (Object pools for common object sizes).

* C++ interoperability and a standard library written using this which expoeses optimized
C++ implementations of a list/array/dictionary.

## Master's Thesis




# Previous Projects

## Bachelor's Thesis (pure math)
[:fontawesome-solid-file-pdf: Regularity of semilinear elliptic partial differential equations with critical Sobolev exponents ](https://www.diva-portal.org/smash/get/diva2:1334760/FULLTEXT01.pdf)

My bachelor's thesis on the topic of weak solutions of semilinear elliptic
equations and their regularity properties. Where the main theorem is the following

Let $\Omega$ be of class $C^2$, $v:\Omega \to \mathbb{R}$, and $\mathbf{B}(x,v):\Omega\times\mathbb{R} \to \mathbb{R}$. If $|\mathbf{B}(x,v)| \leq |v(x)|^\gamma$, for some $\gamma < \frac{2}{n-2}$ and $g\in W^{2,2}(\Omega)$, then there exists a solution $u \in W^{1,2}(\Omega)$ to the equation

\[
\begin{equation}
\begin{aligned}
    \Delta u(x) + \mathbf{B}(x,u) \cdot \nabla u(x) &= 0, \quad x \in \Omega, \\
    u &= g, \quad x \in \partial \Omega. \\ 
\end{aligned}
\end{equation}
\]

##
