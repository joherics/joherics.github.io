---
title: Algorithms and Computing
---


# Algorithms and Data Structures

[Algorithms for modern hardware](https://en.algorithmica.org/hpc/) is an amazing online book
on algorithms and data structures from the view point of modern architectures.
It's one of few texts I've found which actually goes into detail about how to design
algorithms with respect to memory hierarchies, modern compilers.






# Measuring Execution Times

# General Rules On Presenting Data
[https://htor.inf.ethz.ch/publications/img/hoefler-scientific-benchmarking.pdf](Scientific Benchmarking of Parallel Computing Systems)



## Measuring execution times in C
Measuring execution times in C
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


