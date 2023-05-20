---
title: Languages
---

## C++

### CRTP and mixins
The **c**uriosly **r**ecurring **t**emplate **p**attern, or CRTP for short.

```c++
template <typename Derived>
class Base {
};

templaet <typename T>
class Derived : public Based<Derived<T>> {
};
```
## CUDA

### Documentation and Useful Links
These are links to material/references on CUDA which I find useful:

- [CUDA C Programming Guide](https://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf)

- [CUDA Toolkit Documentation v12.0](https://docs.nvidia.com/cuda/index.html)

- [CUDA quick reference by Mark Gates](https://icl.utk.edu/~mgates3/docs/cuda.html)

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
## Python


### Matplotlib

Matplotlib tutorial on [style sheets and rcParams](https://matplotlib.org/stable/tutorials/introductory/customizing.html)

Article on s



### Virtual Environments


## LaTeX 
The place to find the documentation of pretty much any latex package worth having
[CTAN Comprehensive TEXT Archive Network](https://ctan.org)

A webpage I recently found which I wish I'd seen when I was new to TeX [LaTeX USI](https://steeven9.github.io/USI-LaTeX/index.html)





## MkDocs and web

[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme website

For full documentation visit [mkdocs.org](https://www.mkdocs.org).


Project layout

    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.

