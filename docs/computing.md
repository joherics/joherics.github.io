---
title: Computing
---

## Performance Engineering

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



## OpenMP

[OpenMP Reference Card](https://www.openmp.org/wp-content/uploads/OpenMPRefCard-5-2-web.pdf)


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


