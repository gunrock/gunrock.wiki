# Modern C++ Features

Important to know the following modern C++ features when working with `gunrock/gunrock`. Please familiarize yourself with these before looking at the [Programming API](https://github.com/gunrock/gunrock/wiki/API).

## [Lambda Expressions](https://en.cppreference.com/w/cpp/language/lambda) (since C++11)
> Constructs a closure: an unnamed function object capable of capturing variables in scope.
- Learn about the [limitations of lambda expressions in CUDA](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#extended-lambda-restrictions).
- An interesting [issue](https://github.com/NVIDIA/thrust/issues/779).

A simple example.
```cpp
auto sample_lambda = [=] __host__ __device__(int blah) -> bool {
    return true;
};
```

## [Variadic Arguments](https://en.cppreference.com/w/cpp/language/variadic_arguments) (since C++11)
> Allows a function to accept any number of extra arguments.
> Indicated by a trailing `...` (other than one introducing a pack expansion) (since C++11) following the parameter-list of a function declaration.
- Extensively used within the implementation of [`graph_t`](https://github.com/gunrock/gunrock/blob/master/include/gunrock/graph/graph.hxx) class.

```cpp
template <memory_space_t space,
          typename vertex_t,
          typename edge_t,
          typename weight_t,
          class... graph_view_t>
class graph_t : public graph_view_t... { 
    // ... implementation.
}
```

## [Constexpr](https://en.cppreference.com/w/cpp/language/constexpr) (since C++11)
> constexpr - specifies that the value of a variable or function can appear in constant expressions
