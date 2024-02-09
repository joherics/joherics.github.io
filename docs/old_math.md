---
title: Math
---

Here I share some of my math notes as well as links to some of my favourite articles,
books, and math material I've stumbled upon. Hopefully they can be of use!

## My texts and notes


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

[:fontawesome-solid-file-pdf: Weak Solutions of PDEs ](documents/weak_solutions_of_pdes.pdf)
A motivation/introduction to weak solutions of partial differential equations, only neccessary
background is basic real analysis and knowledge of Hilbert spaces.



[:fontawesome-solid-file-pdf: Topological Dynamics notes](documents/Topological_Dynamics_Van_der_Waerden.pdf)
Notes written for a lecture I gave on topological dynamics and
[Van der Waerden's Theorem](https://en.wikipedia.org/wiki/Van_der_Waerden%27s_theorem)
in a PhD course. They are a trimmed down version of some lecture notes posted by Terrence
Tao on his [blog](https://terrytao.wordpress.com/category/teaching/254a-ergodic-theory/)

[:fontawesome-solid-file-pdf: Complex Analysis notes ](documents/ComplexAnalysis.pdf)
Notes containing the essential results in complex analysis:

I have quite a lot of notes/summaries containing the most important results
from a variety of graduate and advanced undergraduate courses I have read, which
I'm merging into one large reference text at the moment.



## Resources, Links and Papers I enjoy


###

Varadarajan, V. S. (1958). Weak Convergence of Measures on Separable Metric Spaces. Sankhyā: *The Indian Journal of Statistics* (1933-1960), 19(1/2), 15–22. http://www.jstor.org/stable/25048364
### Topology

Furstenberg, H., Weiss, B. Topological dynamics and combinatorial number theory. *J. Anal. Math.* **34**, 61–85 (1978). https://doi.org/10.1007/BF02790008

### Topological Data Analysis
Three great overview articles:

Carlsson, Gunnar. 2009. “Topology and Data.” *Bulletin of the American
Mathematical Society* 46 (2): 255–308.

Ghrist, Robert. 2008. “Barcodes: The Persistent Topology of Data.”
*Bulletin of the American Mathematical Society* 45 (1): 61–75.


Otter, Nina, Mason A. Porter, Ulrike Tillmann, Peter Grindrod, and
Heather A. Harrington. 2017. “<span class="nocase">A roadmap for the
computation of persistent homology</span>.” *EPJ Data Science* 6 (1).
<https://doi.org/10.1140/epjds/s13688-017-0109-5>.



### Persistent Homology libraries

[Ripser :simple-github:](https://github.com/Ripser/ripser)

[Ripser++ :simple-github:](https://github.com/simonzhang00/ripser-plusplus)

[giotto-ph :simple-github:](https://github.com/giotto-ai/giotto-ph)

### Analysis Resources

Juha Kinnunen (Aalto University) has written fantastic lecture notes on measure theory and real analysis.
I think that he manages to describe the fundamental ideas and concepts much better
than most textbooks in the field. They are available for free at the lecture notes section
which can be found on his [website](https://sites.google.com/view/jkkinnun/home).

- [Measure and Integral](https://math.aalto.fi/~jkkinnun/files/measure_and_integral.pdf)
- [Real Analysis](https://math.aalto.fi/~jkkinnun/files/real_analysis.pdf)


[Gerald Teschl's webpage](https://www.mat.univie.ac.at/~gerald/ftp/index.html#ln)


### SMC and MCMC links

[Particles :simple-github:](https://github.com/nchopin/particles) Python library for SMC

[An Introduction to Sequential Monte Carlo](https://link.springer.com/book/10.1007/978-3-030-47845-2)


[Feynman-Kac models and interacting particle systems](https://people.bordeaux.inria.fr/pierre.delmoral/simulinks.html)
links by Pierre Del Moral

Arnaud Doucet
[Sequential Monte Carlo Methods & Particle Filters Resources](https://www.stats.ox.ac.uk/~doucet/smc_resources.html)

[Stochastic Simulation](http://people.maths.ox.ac.uk/~gilesm/mc/stoch_sim/) page by Mike Giles


[Chopin et al blog](https://statisfaction.wordpress.com)


### RNG links

[Pierre L'Ecuyer's publications](https://www.iro.umontreal.ca/~lecuyer/papers.html)

[xoshiro/xoroshiro](https://prng.di.unimi.it) - Sebastiano Vignas webpage

[www.pcg-random.org](https://www.pcg-random.org) PCG family blog by Melissa O'neill.
The [pcg paper](https://www.pcg-random.org/pdf/hmc-cs-2014-0905.pdf).


[Pseudo Random Number Generators](https://www.agner.org/random/) - Agner fogs webpage.

[prng google forum](https://groups.google.com/g/prng)


### RNG Testing libraries

[TestU01 :simple-github:](https://github.com/umontreal-simul/TestU01-2009)

[PractRand :simple-github:](https://pracrand.sourceforge.net)


### ML

[Probabilistic Machine Learning book 1](https://probml.github.io/pml-book/book1.html)

[Probabilistic Machine Learning book 2](https://probml.github.io/pml-book/book2.html)

### Probabilistic Graphical Models

[Lectures on Graphical Models](http://web.math.ku.dk/~lauritzen/papers/gmnotes.pdf)
by Steffen L. Lauritzen.

[Graphical Models, Exponential Families, and Variational Inference](https://people.eecs.berkeley.edu/~wainwrig/Papers/WaiJor08_FTML.pdf)
by Martin J. Wainwright and Michael I. Jordan.

[Lecture Notes](https://perso.ens-lyon.fr/antoine.barrier/en/documents/lecture_notes/MVA_PGM_course.pdf) by Antoine Barrier.






