
# C++

## STL implementations
- [libstdc++](https://gcc.gnu.org/onlinedocs/libstdc++/latest-doxygen/index.html) GNU's C++ STL implementation.

- [:material-github: libc++](https://github.com/llvm/llvm-project/tree/main/libcxx) Clang's C++ STL implementation.

## Useful Links & Resources

- [:material-web: hackingcpp](https://hackingcpp.com) Articles, Cheat Sheets and tutorials for modern C++ and standard library features.

- [:material-web: cppreference](https://en.cppreference.com/w/) Reference for entire C++ std library

- [:material-web: C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) C++ core guidelines maintained by Bjarne Stroustrup and Herb Sutter.

- [:simple-github: cppexamples](https://github.com/wertysas/cppexamples) Examples of various c++ idioms, patterns, and STL functionality.

### Books :books:
I've read a ton of books on C++, these are the books which I
find to be both excellent and (more or less) up to date with modern C++.

- [The C++ Programming Language](https://www.stroustrup.com/4th.html)
A very thorough guide/reference of modern C++, which covers most of the language. I really like this book!

- [C++ Templates - The Complete Guide](http://www.tmplbook.com) Solid reference for template metaprogramming. The next step after this book is usually to look at STL implementations.

- [C++ Concurrency in Action](https://www.manning.com/books/c-plus-plus-concurrency-in-action-second-edition)
Great book covering C++ standard library concurrency and parallel computing. If you're interested
in OpenMP, MPI or other resources on parallel or distributed programming I suggest you look at
my recommended resources on my [computing page](computing.md)



## Array Indexing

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



## Memory and Allocators

### Object Size and ``sizeof``
The size of a an object of type T can be found by using the operator ``sizeof(T)``.
It's a constant expression which resturns the number of bytes of ``T`` as  a``size_t``.
A **byte is at least 8 bits, but may be larger** (architecture-dependent) and the number of bits per
byte is stored in the macro ``CHAR_BIT`` defined in the ``<climits>`` header.

Compiler is responsible of


### Object Alignment, ``alignof`` and ``alignas``

```c++
template<typaname T>
void print_class() {
    std::cout << "The size of class: " << typeid(T).name() << "is: " << sizeof(T) << " bytes\n"
}
```

### Checking if a pointer points to memory inside a region
Comparing pointer's can be tricky. There is good blog post which show the
intriciacies of pointer comparisons and memory regions by Raymon Chen:
* [How to check if a pointer is in a range of memory](https://devblogs.microsoft.com/oldnewthing/20170927-00/?p=97095)

In C++ there i s a nice solution to the problem, using function objects from the
``<functional>`` header. The ``std::less`` and ``std::greater`` function objects
are guaranteed produce a strict total order for pointer types ``T*`` even if the ``<`` operator
does not. See [std::less cppreference](https://en.cppreference.com/w/cpp/utility/functional/less)
and the pages for the other functional comparison operators.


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






## Tmux
The Tmux Cheat Sheet webpage: [tmuxcheatsheet.com](https://tmuxcheatsheet.com/)

Creating a new sesstion:
```
tmux new -s [session_name]
```

Attaching to a session:
```
tmux a -t [session_name]
```

Killing a session:
```
tmux kill-session -t [session_name]
```

## LaTeX 

- [:octicons-file-16: LaTeX/Mathematics Wikibooks](https://en.wikibooks.org/wiki/LaTeX/Mathematics)
short reference for latex math typestting and symbols.

- [:material-web: CTAN Comprehensive TEXT Archive Network](https://ctan.org)

A webpage I recently found which I wish I'd seen when I was new to TeX [LaTeX USI](https://steeven9.github.io/USI-LaTeX/index.html)





## MkDocs and web

[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme website

For full documentation visit [mkdocs.org](https://www.mkdocs.org).


Project layout

    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.

