---
title: Scientific Computing
---

Have you ever been interested in optimizing a piece of code and looked for
some solutions on the internet. I've read too many comments on StackOverflow
bashing some poor fellow with the answers:

*Premature optimization is the root of all evil*

*Use a library instead*

But someone has to write the code for these libraries, and what if you're just
interested in optimizing the code for fun. Perhaps, you find it interesting (like me)
to try and get every last percent of performance out of your hardware. **Here is a collection of good
resources that I wish I knew about when I was starting out with optimization and performance engineering.**

Who am I to give this advice? I'm by no means an expert but I've taken several courses in HPC
and CUDA as part
of my master's degree in CS (Specializing in High Performance Computing)
and have attended summer schools, in both HPC and CUDA programming.

## Always Profile and Benchmark



## Three Layers of Performance
I think it's fair to say that there are three layers


## Speedup, Almdahl's Law and Measurements



## Parallel programming Books

Here are some books that I can really recommend for different parallel programming.

### OpenMP

* [The OpenMP Common Core: Making OpenMP Simple Again](https://mitpress.mit.edu/9780262538862/the-openmp-common-core/) - This book is an excellent introduction to OpenMP, but it also introduces some of the fundamental concepts
of parallel programming in general (e.g. Almdahl's law and false sharing).

* [Using OpenMP - The Next Step](https://mitpress.mit.edu/9780262534789/using-openmpthe-next-step/) -
Discusses more advanced topics, goes deeper into hardware and performance. Personally I find the affinity and tasking parts most interesting.

* [High Performance Parallel Runtimes](https://www.degruyter.com/document/doi/10.1515/9783110632729/html?lang=en) -
Great if you want to understand more about how OpenMP/parallel runtimes works under the hood.
  

[OpenMP Reference Card](https://www.openmp.org/wp-content/uploads/OpenMPRefCard-5-2-web.pdf)


### Cuda

[Programming in Parallel with CUDA
A Practical Guide](https://www.cambridge.org/se/universitypress/subjects/mathematics/computational-science/programming-parallel-cuda-practical-guide?format=HB&isbn=9781108479530) by Richard Ansorge  
This book is a great introduction to CUDA for anyone accustomed to modern C++. It includes
modern CUDA topics such as cooperative groups and even touches on CUDA graphs.
Simply put, a must have!

## General performance tuning resources, links and blogs.

[Software Optimization Resources](https://www.agner.org/optimize/) by Agner Fog.

[easyperf.net](https://easyperf.net) Especially I'd recommend that you get Denis
[book](https://book.easyperf.net/perf_book)
"performance analysis and tuning on modern cpus", it's free!

[Johnny's Software Lab](https://johnnysswlab.com)

[gprofng](https://sourceware.org/pipermail/binutils/2021-August/117665.html) I'm looking
forward to the release of this profiling tool, when the gui is available. From what I've seen
it look really promising.

[How to Benchmark Code Execution Times on Intel IA-32 and IA-64 Instruction Set Architectures](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/ia-32-ia-64-benchmark-code-execution-paper.pdf)


### Scalasc and ScoreP

```
scorep [compiler_command]
```
e.g.

```
scorep g++ main.cpp -o a.out
```


## General Rules On Presenting Data
[https://htor.inf.ethz.ch/publications/img/hoefler-scientific-benchmarking.pdf](Scientific Benchmarking of Parallel Computing Systems)





## MPI
[MPICH documentation](https://www.mpich.org/static/docs/latest/)



## General RNG reources

**Good General Resources**  
[Pierre L'Ecuyer's publications](https://www.iro.umontreal.ca/~lecuyer/papers.html)

[xoshiro/xoroshiro](https://prng.di.unimi.it) - Sebastiano Vignas webpage

[www.pcg-random.org](https://www.pcg-random.org) PCG family blog by Melissa O'neill.
The [pcg paper](https://www.pcg-random.org/pdf/hmc-cs-2014-0905.pdf).

[Pseudo Random Number Generators](https://www.agner.org/random/) - Agner fogs webpage.

[prng google forum](https://groups.google.com/g/prng)


**RNG Testing Libraries**  
It's almost paradoxical that we can statistically test whether the output of an RNG is "random".
I think Knuth covers some of the basic ideas of this theory pretty well in TAOCP vol. 2 ch. 2.
However, these are two libraries I'm aware of are *"good"* and have used. People
mention DieHarder as well, but it's not as extensive as these. The practrand documentation
on sourceforge has some nice links. Note


[TestU01 :simple-github:](https://github.com/umontreal-simul/TestU01-2009)

[PractRand (sourceforge):](https://pracrand.sourceforge.net) (most extensive) **Note** the sourceforge url is
[https://pracrand.sourceforge.net](https://pracrand.sourceforge.net) **without the t**.

### Using TestU01 in C++
Note that TestU01 is a C-library and expects a function pointer
to a prng function. In C++ we generally have RNG classes.
The following example shows how you can pass a pointer
of a class method (operator() in this case)
as a C function pointer and use TestU01 from C++.

Here is a C++ implementaion of the KISS generator:
```c++ title="kiss.hpp"
#include <cstdint>

using uint32 = std::uint32_t;

// Marsaglia's KISS generator
class KISS {
private:
    std::uint32_t x=123456789, y=362436000, z=521288629, c=7654321;
    const uint64_t a = 698769069; //ULL; is this required
    uint64_t t;
public:
    double random();
    uint32_t operator()() {
        x = 69069*x + 12345;
        y ^= (y<<13);
        y ^= (y>>17);
        y ^= (y<<5);
        t = a*z + c;
        c = (t>>32);
        return x+y+(z=t);
    }
};
```

The code below
```c++ title="kiss_test.cpp"
#include "kiss.hpp"

extern "C" {
#include "TestU01.h"
}

KISS *kiss_generator;
KISS generator = KISS();

extern "C" {
unsigned int kiss_random() {
    return kiss_generator->operator()();
}
}

int main()
{
// Create TestU01 PRNG object for our generator
kiss_generator = &generator;
unsigned int (*C_generator) () = kiss_random;
unif01_Gen *gen = unif01_CreateExternGenBits("KISS", C_generator);

// Run the tests.
bbattery_SmallCrush(gen);

// Clean up.
unif01_DeleteExternGenBits(gen);

return 0;
}

```


## CUDA

### Documentation and Useful Links
These are links to material/references on CUDA which I find useful:

- [CUDA C Programming Guide](https://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf)

- [CUDA Toolkit Documentation v12.0](https://docs.nvidia.com/cuda/index.html)

- [CUDA quick reference by Mark Gates](https://icl.utk.edu/~mgates3/docs/cuda.html)

- [Mike Giles Cuda Course Page](https://people.maths.ox.ac.uk/~gilesm/cuda/index.html)

### CUDA types
Cuda contains predefined vector types with 1-4 variables of the following primitve types:
``char``, 
``short``, 
``uint``, 
``int``, 
``long``, 
``ulong``, 
``longlong``, 
``ulonglong``, 
``float``, and 
``double``.

A cuda vector type can be defined for any of the above types by appending a number between
1-4 after the typename. The elements of the vector types are named ``x``, ``y``, ``z``, and ``w``,
thus a 4-vector ``vec`` can access its 4 elements by ``vec.x``, ``vec.y``, ``vec.z``, ``vec.w``.

The constructor of the vector types
```cuda
uint3, uint_vector
```

Alignment considerations for these types are found in the appendix B.3 of the CUDA C
programming guide.


### Grids, Threads and Warps
CUDA kernels are executed by **threads** which are grouped into different **thread blocks**. Thread
blocks can at most consist of 1024 threads on modern NVIDIA GPUs. The reason for this is
that **all threads in a block must be executed on the same SMC** (streaming multiprocessor core).
 

There are two parameters used when launching a CUDA kernel to configure the threads and thread
blocks used by the kernel. They are either of type `int` or `dim3`, where
```cuda
struct uint3 { unsigned int x; unsigned int y; unsigned int z; }
struct dim3 { unsigned int x; unsigned int y; unsigned int z; }
```

The firs parameter specifies the number of thread blocks and
also

```cuda
<<<blocks, threads>>>cudaKernel(...);
```


### Synchronized Memory Copies


```cuda
cudaError_t cudaMemcpy (void* dst, const void* src, size_t count, cudaMemcpyKind kind)

// allocation
data_type* dA, hA;
hA = (data_type*) malloc(size);
cudaMalloc(&dA, size);

// device to host transfer
cudaMemcpy(dA, hA,size, cudaMemcpyHostToDevice);

// host to device transfer
cudaMemcpy(hA, dA,size, cudaMemcpyDeviceToHost);
```


### Pinned Memory

Pinned memory is easiest created with the function ``cudaHostAlloc`` is equivalent to ``cudaMallocHost`` when called with the flag ``cudaHostAllocDefault`` or 0 which is the value of the flag.

```cuda
cudaError_t cudaHostAlloc(void** hostPointer, size_t size, unsigned int flags);
// example usage
cudaHostAlloc((void**) hostPointer, N*sizeof(double), cudaHostAllocDefault);
```

It is preferable to batch small arrays/variables into one larger pinned memory array
for data transfers between device and host.

### Streams and Asynchronous Memory Movement

It is possible to execute cuda kernels and memory data transfers
asynchronously. Especially, parallel execution of cuda kernels and memory
is possible wich CUDA streams.

```cuda
cudaStream_t cudastream;
```

## Mdpsan and multidimensional arrays

### C-style
Let $A$ be a $m\times n$ matrix ($m$ rows and $n$ columns).

$$
A = \begin{pmatrix}
  a_{0,0} & a_{0,1} & \cdots & a_{0,n-1} \\
  a_{1,0} & a_{1,1} & \cdots & a_{1,n} \\
  \vdots  & \vdots  & \ddots & \vdots  \\
  a_{m-1,0} & a_{m,1} & \cdots & a_{m-1,n-1}  
\end{pmatrix}
$$

There are two major storage layouts for dense matrices in memory:

**row-major** (C-style) array indexing of A stores the elements with rows at contiguous
memory locations:
```c++
    a_ij =  A[n*i + j]
```

$$
    A = (a_{0,0}, a_{0,1}, \dots, a_{0,n-1}, a_{1,0}, a_{1,1}, \dots, a_{1, n-1}, \dots, a_{m-1, n-1}).
$$

**column-major** (Fortran-style) array indexing of A stores the elements
```c++
    a_ij =  A[m*j + i]
```

$$
    A = (a_{0,0}, a_{1,0}, \dots, a_{m-1,0}, a_{0,1}, a_{1,1}, \dots, a_{m-1, 1}, \dots, a_{m-1, n-1}).
$$

Assume that $A$ is a submatrix of a larger $m_M \times n_M$ matrix $M$. Then the indexing must
take this into account. The **leading dimension** of $A$ is defined as the column/row size 
of the super-matrix $M$ if $M$ is row/column-major.


### mdspan

The multidimensioanl span, i.e. **mdspan** is part of C++ 23 standard library, however there is
reference implementation which is part of Kokkos and available at github [:simple-github: mdspan](https://github.com/kokkos/mdspan). Anyone who has worked with optimizing linear algebra kernels or simply used the
BLAS api will understand the value of this.

**References**

- [:octicons-file-16: mdspan proposal](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p0009r16.html)
- [:simple-youtube: Multidimensional C++](https://youtu.be/aFCLmQEkPUw) CppNorth 2022 talk by Bryce Adelstein Lelbach, the best mdspan overview/introduction I have found on how to actually use it.




