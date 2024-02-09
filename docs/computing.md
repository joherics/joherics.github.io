---
title: Scientific Computing
---

Have you ever been interested in optimizing a piece of code and looked for
some solutions on the internet. I've read too many comments on StackOverflow
bashing some poor fellow with the answers:

*Premature optimization is the root of all evil*

*Use a library instead*

But someone has to write the code for these libraries, and what if you're just
interested in optimizing the code. Perhaps, you find it interesting (like me)
to optimize and write efficient code. **Here is a collection of good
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


## Measuring execution times in C and C++
### C++ and std::chrono
Finally std::chrono got os operator and in C++ 20 we can
now send a std::chrono::duration directly to an os!



### C and sys/time.h
Measuring execution times in C, quick and dirty!
``` c
#include<sys/time.h>

// Timer functions note, returns time in sec
double mysecond() {
  struct timeval tp;
  struct timezone tzp;
  int i;
  i = gettimeofday(&tp, &tzp);
  return ((double)tp.tv_sec + (double)tp.tv_usec * 1.e-6);
}

// Example measurement
int ITERATIONS = 100;
double t1 = mysecond();
for (j=0; j<ITERATIONS; j++)
  for (i=0; i<N; i++) {
    FUNCTION_TO_BE_MEASURED() // Make sure this is not optimised away by the compiler
  }
double t2 = mysecond();

printf("Execution time: %11.8f s (average over %d iterations)\n",
         (t2 - t1) / ((float)ITERATIONS), ITERATIONS);
```


