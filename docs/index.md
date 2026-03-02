---
hide:
    - navigation
    - toc
---

# About me

![alt](images/greenland.png){ width=400, align=right }

I am a computational Scientist in the research department at [**ECMWF**](https://www.ecmwf.int/en/about) (European Centre for Medium-Range Weather Forecasts) where I work on the GPU adaptation and optimization of our numerical weather prediction system, the IFS, as part of [Destination Earth](https://destine.ecmwf.int). Currently, I am working
on an optimized GPU version ECMWF's radiation scheme. I have also contributed to the development of our GPU-aware data structures library, FIELD API, and our Fortran-GPU transpiler, Loki.


Prior to joining ECMWF I studied Engineering Physics (Teknisk Fysik) with a M.Sc. degree in
Computer Science, specializing in scientific computing and Monte Carlo methods on GPUs. I also studied pure mathematics at KTH and Stockholm University, specializing in analysis, probability theory, and PDEs. Before starting my master's studies I worked as a research engineer for 2 years at a startup developing indoor positioning systems for mobile devices. Working mainly on state estimation and bayesian filtering and signal processing using methods from machine learning.


When I'm not doing math or programming I enjoy being outdoors, especially in the mountains
climbing and skiing. I have played the piano since I was five and I love everything
composed by Bach and Beethoven. I've also dabbled in compiler theory and implementation. Have a look at some of my projects and texts below if you want to get a sense of what I like. Maybe you can find something interesting related to math, scientific computing, C++, or  compilers, but  **this site is very much a work in progress!**


### Math 

[:fontawesome-solid-file-pdf: **Large Deviations and Weak Convergence of Measures, with applications to Monte Carlo Estimators**](documents/large_deviations_and_weak_convergence_of_measures.pdf) (M.Sc. thesis) - [:fontawesome-solid-file-pdf: slides](documents/large_deviations_weak_convergence_slides.pdf)

- Studies weak convergence and the $\tau$-topology on the space of finite signed measures, and large deviations
of sums of i.i.d. random variables. Proves Sanov's and Cramér's theorems in their most general forms.
- Awarded **Mittag-Leffler Prize** for mathematical thesis work of significant scientific value.
- Awarded [**SMC Prize**](https://www.math-stockholm.se/en/priser/stockholm-mathematics-centre-prizes-for-excellent-doctoral-dissertations-and-master-theses-2023-2024-1.1372339) for excellent master thesis.

[:fontawesome-solid-file-pdf: **Regularity of semilinear elliptic partial differential equations with critical Sobolev exponents**](https://www.diva-portal.org/smash/get/diva2:1334760/FULLTEXT01.pdf) (B.Sc. thesis)


<!---
- Develops the theory of weak convergence of measures and introduces the $\tau$-topology on
the space of finite signed measures. Proves that the strong law of large numbers for the
empirical distributions of the importance sampling estimator.
- Develops the central theory for large deviations of i.i.d. random variables in topological linear spaces. Proves Cramér's theorem in Polish spcaces and shows how Sanov's
Theorem in the $\tau$-topology can be proved using projective systems, using results due to de Acosta.


[:fontawesome-solid-file-pdf: slides](documents/large_deviations_weak_convergence_slides.pdf) 
[:fontawesome-solid-file-pdf: **Weak Solutions of PDEs**](documents/weak_solutions_of_pdes.pdf)  
A motivation/introduction to weak solutions of partial differential equations, only neccessary
background is basic real analysis and knowledge of Hilbert spaces.



[:fontawesome-solid-file-pdf: **Topological Dynamics notes**](documents/Topological_Dynamics_Van_der_Waerden.pdf)  
Notes written for a lecture I gave on topological dynamics and
[Van der Waerden's Theorem](https://en.wikipedia.org/wiki/Van_der_Waerden%27s_theorem)
in a PhD course. They are a trimmed down version of some lecture notes posted by Terrence
Tao on his [blog](https://terrytao.wordpress.com/category/teaching/254a-ergodic-theory/)
-->


### Scientific Computing & Code Projects

[:fontawesome-solid-file-pdf: **Gamma Random Variable generation on GPUs using CUDA**](documents/gamma_rng_on_gpus.pdf) (M.Sc. thesis
[:fontawesome-solid-file-pdf: slides](documents/gamma_rng_slides.pdf))

* [:simple-github: **gammaRNG**](https://github.com/wertysas/gammaRNG)


* Explains the theory of random number generation on GPUs and implements several algorithms
for gamma random number generation in CUDA as inline kernels templated on PRNG and
float type. 

* [**Example notebook**](https://colab.research.google.com/drive/1nUAEsqd1u1J5OVQPbihVZ8OKk_tsHEro?usp=sharing) on Google Colab showing how to compile the code and benchmark generators using the included benchmark class.

<!---
[:fontawesome-solid-file-pdf: **Computation of Vietoris-Rips Persistence Barcodes A Performance Study**](documents/project_course_hpc_persistent_homology.pdf) ([:fontawesome-solid-file-pdf: slides](documents/project_course_hpc_persistent_homology_slides.pdf)) Performance study of a parallel lock-free algorithm for computating Vietoris-Rips peristent homology barcodes.
-->


[:simple-github: **cLoxpp**](https://github.com/wertysas/cloxpp)
**A Compiler and Virtual Machine, for the lox programming language**  
Based on the later chapters of the book [Crafting Interpreters](https://craftinginterpreters.com/) by Robert
Nystrom. However written entirely in modern C++ instead of C.
Also adds functionality not covered by Nystrom, including:

* Extended bytecode, which yields increased performance and adds support for compiling more constants.

* Custom Memory Manager with custom allocator support (I have played around with object pools for common object sizes).



### Primary Interests
<!---
 I love working on problems where I can combine my knowledge in mathematics and scientific computing to write/improve scientific sofware. But I also have an interest in pure mathematics. My primary areas of interest are:
-->


**Mathematics**  
Probability Theory, especially Large Deviations and
its applications to Stochastic Simulations and rare events. PDEs, existence
and regularity of weak solutions. Weak topologies and convergence in the space of
finite signed measures and its subspaces (e.g. probability measures).

**Monte Carlo Methods & Random Number Generation**  
Esepcially Sequential Monte Carlo and filtering applications.
Interested in RNGs especially for multithreaded and gpu settings,
both from reproducibility and performance perspective.

**Scientific Computing & Parallell Programming**  
Optimization of scientific software and parallell algorithms. Especially GPU programming
and optimization.

