---
title: Math
---
# Math texts
Notes containing the essential results in complex analysis:
[Complex Analysis notes :fontawesome-solid-file-pdf:](documents/ComplexAnalysis.pdf){ .md-button }

Notes written for a lecture I gave on topological dynamics for a PhD course.
This is a trimmed down version of the material of lecture notes posted Terrence
Tao on his [blog](https://terrytao.wordpress.com/category/teaching/254a-ergodic-theory/):
[Topological Dynamics notes :fontawesome-solid-file-pdf:](documents/Topological_Dynamics_Van_der_Waerden.pdf){ .md-button }

My bachelor's thesis on the topic of weak solutions of semilinear elliptic
equations and their regularity properties.
[Regularity of semilinear elliptic partial differential equations with critical Sobolev exponents :fontawesome-solid-file-pdf: ](https://www.diva-portal.org/smash/get/diva2:1334760/FULLTEXT01.pdf)

# Useful links and Websites
Arnaud Doucet (Oxford Professor has a nice page with SMC and Particle filter links:
 [Sequential Monte Carlo Methods & Particle Filters Resources](https://www.stats.ox.ac.uk/~doucet/smc_resources.html)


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


