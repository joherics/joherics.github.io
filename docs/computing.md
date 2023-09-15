---
title: Scientific Computing
---

# Performance Models


## Matrix-Matrix Multiply
```c
for (i=0; i<n; i++) {
  for (j=0; j<n; j++) {
    for (k=0; k<n; k++) {
        C[i][j] += A[i][k] * B[k][j]
    }
    
  }
}

```
This algorithm has $n^3$ floating point operations.


# Parallelism and Multicore CPUs

## Speedup
Speedup $S$ can be defined as
$$ S = \frac{T_B}{T} $$
Where $T_B$ is the baseline and $T$ is the measured execution of the code. For parallel algorithms and applications one is usually interested to the speedup with respect to  the number of processors or threads, $p$, in comparison to the execution time for 1 processor. In this case we have
$$ S = \frac{T_1}{T_p}. $$

It is possible that $S > p$, for memory bound computations. A perfect example is if $M$ is the total memory usage by the memory


## Multicore
Some resources are shared between the cores.
* Larger Caches
* Often memory bandwidth is a bottleneck, for shared caches and memory when all/many cores are used.

## Process Vs Thread

### Thread
A thread consists of
* a program counter
* a stack
* registers 
Thread are typically lightweight, with low overhead

### Process

A process has

# OpenMP
To use OpenMP we must include the openmp header


## Basic Functions
```c
// to be compiled with -fopenmp on gcc
#include "omp.h" // or <omp.h>

// Sets the default number of threads used for subsequent parallel regions
void omp_set_num_threads(int num_threads);


// Returns the thread number between 0 and num_threads
int omp_get_thread_num();


// returns the number of threads in the team.
int omp_get_num_threads();


// returns time from a reference point measured in seconds.
// used for timing blocks of code.
double omp_get_wtime();
```


## Compiler Directives
```c
#pragma omp parallel
{
// Code inside this scope will be executed by each thread.
} // end of parallel region


# pragma omp parallel for

```

As an example the function below will set the threads to be used to $n$ and print
Hello World $n$ times, once from each thread.
```c
#include <omp.h>
#include <stdio.h>

void hello_world(int n_threads) {
  omp_set_num_threads(n_threads);
  #pragma omp parallel
  {
  int thread_id = omp_get_thread_num(); // local variable, each thread has its copy.
  printf("Hello World, this is thread %d\n", thread_id); // will be printed once by
  }
}
```





## Distributed memory computing and MPI
A simple performance model for the time to move data between nodes

$$ T = s + rn, \quad s=latency, \quad r=\frac{1}{bandwidth}, \quad n=length. $$

On modern HPC systems
* latency $s \approx 1-10$ $\mu$sec.
* bandwidth $\approx 0.1-10$ GB/s.

This is a very simple model but is often enough.



## Groups and Processes

A group is a collection of processes. Messages in MPI is sent and received in a **context** (the same context). A group and a context constitute a **communicator**. The **default communicator**
MPI_COMM_WORLD has the group which contains all initial processes. The rank of a process is relative to the group.

### MPI Basic Blocking - Sending
```c
MPI_Send(start, count ,datatype, dest, tag, comm);
start - memory/start address of the variable/array
count - length of memory buffer e.g. 1 if single val or array length
datatype - MPI datatype corresponding to data
dest - rank of process which the buffer is sent to given the communicator comm
tag - message ID
comm - communicator of the group
```
The **buffer** is the memory we are sending e.g. what's described by start, count, and datatype.
The **buffer** memory can be used safely from the process sending once the function MPI_Send has returned.

Thus sending a float to the process with rank 1 in MPI_COMM_WORLD is done by
```c
MPI_Send(&a, 1, MPI_FLOAT, 1, 0, MPI_COMM_WORLD);
```

### MPI Basic Blocking - Receiving

```c
MPI_Recv(start, count, datatype, source, tag, comm, status)
start - memory/start address of the variable/array to write to
count - length of memory buffer e.g. 1 if single val or array length
datatype - MPI datatype corresponding to data
source - rank of process which is sending given the communicator comm
tag - message ID
comm - communicator of the group
status - more information
```
This function waits until there is a message from source with a matching ta and writes
this to the buffer. MPI_ANY_SOURCE can be used to specify that messages can come from any process. It is possible to receive a message with lower count than, however a larger count will result in an error.

Example of receiving a message like the one sent above from process 0 to rank 1 in MPI_COMM_WORLD is done by
```c
MPI_Recv(&b, 1, MPI_FLOAT, 0, 0, MPI_COMM_WORLD, /status);
```





## Python Plots
```python
import matplotlib.pyplot as plt
from matplotlib import rcParams



# Font size Update
rcParams.update({'font.size': 20})

xlabel = 'Number of particles: N'
ylabel = 'Execution time (s)'
fig, ax = plt.subplots(figsize=(16, 10))
title = 'N-body simulation execution times'
ax.set_xlabel(xlabel)
ax.set_ylabel(ylabel)
plt.grid(True, which="both")
ax.set_xticks(N, minor=True)
ax.errorbar(N, nbody_t, yerr=nbody_std, marker='o', linestyle=":", linewidth=2.0, label='nbody reduced')
ax.plot(N, [reduced_model(n) for n in N], marker='o', linestyle=":", linewidth=2.0, label='nbody reduced (simple estimate)') # simple model 
ax.legend()
fig.suptitle(title)
fig.tight_layout()
#fig.savefig("figures/stream_"+stream_type+".pdf", format="pdf")
plt.show()
```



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


