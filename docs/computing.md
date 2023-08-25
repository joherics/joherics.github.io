---
title: Scientific Computing
---




## Parallel programming

### Books

* [The OpenMP Common Core: Making OpenMP Simple Again](https://mitpress.mit.edu/9780262538862/the-openmp-common-core/) - This book is an excellent introduction to OpenMP, but it also introduces some of the fundamental concepts
of parallel programming in general (e.g. Almdahl's law and false sharing).

* [Using OpenMP - The Next Step](https://mitpress.mit.edu/9780262534789/using-openmpthe-next-step/) -
Discusses more advanced topics, goes deeper into hardware and performance. Personally I find the affinity and tasking parts most interesting.

* [High Performance Parallel Runtimes](https://www.degruyter.com/document/doi/10.1515/9783110632729/html?lang=en) -
Great if you want to understand more about how OpenMP/parallel runtimes works under the hood.
  

[OpenMP Reference Card](https://www.openmp.org/wp-content/uploads/OpenMPRefCard-5-2-web.pdf)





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
[MPICH documentation](https://www.mpich.org/static/docs/latest/www3/MPI_Allgather_c.html)


## Measuring execution times in C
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


## When Stack Overflow is like [*The blind leading the blind*](https://en.wikipedia.org/wiki/The_blind_leading_the_blind)

If you are interested in optimizing and writing efficient code (i.e. code that utilizes most out of
the hardware it's running on), then Stack Overflow can be your biggest enemy. Oftentimes people
comment on, and even answer, questions related to these topics, by quoting Knuth:

*Premature optimization is the root of all evil*

This is often followed by some rant about how you should profile your code or use a library (at least they got that
somewhat right) with suggestions on how to profile using some outdated profiler. This can be very
tiresome for someone who wants to learn more about how to write efficient code. Someone has to
develop all these libraries (it's not all old Fortran 77). But don't despair
there are great resources out there if you look elsewhere. Hopefully some of the resources I share
here can help you on your path.

**Whenever I see someone quote Knuth on Stack Overflow I raise my eyebrows.** I'm a true admirer of
Knuth and his contributions to Computer Science, Mathematics, and Scientific/Professional Typesetting.
Due to Knuths (and some of his works fame, e.g. TAOCP) there are quite a few people who reference
his works without having read them. This is often the case when people reference TAOCP
on Stack Overflow. I've personally read most of volume 2 of TAOCP, and several
sections from other volumes and it's a heavy read (this is coming from a pure mathematician).


