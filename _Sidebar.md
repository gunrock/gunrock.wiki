## [Gunrock](https://github.com/gunrock/gunrock/wiki)
- [[Overview]]
- [[Publications]]
- [[Presentations]]
- [pygunrock](https://github.com/gunrock/gunrock/tree/main/python)
- [Copyright and License](https://github.com/gunrock/gunrock/tree/main/LICENSE)
- [[Developers and Contributors]]
  - [Essentials](https://github.com/gunrock/essentials/graphs/contributors)
  - [Gunrock](https://github.com/gunrock/gunrock/graphs/contributors)
- [[Frequently Asked Questions]]
- [[Acknowledgments]]

## Getting Started
- [[Programming Model]]
- [[Gunrock Operators]]
- [[Graph Algorithms]]
- Getting Essentials
  - Gunrock For [[Linux]]
  - Gunrock For [[Windows]]
  - [Gunrock For Max OSX](https://developer.nvidia.com/nvidia-cuda-toolkit-developer-tools-mac-hosts)
- [(GitHub Template) `gunrock` project example](https://github.com/gunrock/applications)


## Experimentals
- [MGPU, Python, Docs](https://github.com/gunrock/gunrock/wiki/Multiple-GPUs-And-Python) (needs review)
- [Boolmap Frontier](https://github.com/gunrock/gunrock/tree/main/include/gunrock/framework/frontier/experimental/boolmap_frontier.hxx)
- [Hypergraphs](https://github.com/owensgroup/hypergraphs) (private)

## Developers
- [[Modern CPP Features]]
- Programming Interface Examples ([[API]])
  - [`gunrock::graph_t`](https://github.com/gunrock/gunrock/wiki/API#graph)
  - [`gunrock::operators::`](https://github.com/gunrock/gunrock/wiki/API#operator)
  - [`gunrock::frontier_t`](https://github.com/gunrock/gunrock/wiki/API#frontier)
- [[Style Guide]]
- Understanding the **[[code structure]]**
- [[Git Workflow]]

### Debugging, Profiling and Testing
- [[Debugging]] with `cuda-memcheck` and `cuda-gdb`
- [[Profiling]] with NVIDIA Nsight Systems and Compute
- [[Unit testing with GoogleTest]]
- [[Performance analysis]]

### Tutorials
- [[How to write a new graph algorithm]]
- [[PageRank]]: From `networkx` to `gunrock`
- [[How to write parallel operators]]
- [[How to add a new graph representation]]
- [[How to add a new frontier representation]]
- [How to add multiple GPU support](https://github.com/gunrock/gunrock/discussions/70)
- [How to bind an application to python](https://github.com/bkj/python_gunrock)
- [How to use `thrust`/`cub`](https://docs.nvidia.com/cuda/thrust/index.html)

### Design Choices
- [[Graph Abstraction]]
- [[Frontier Abstraction]]
- [[Allocating Data for an Algorithm]]

### Utilities and Tools
- [Visual Studio Code](https://developer.nvidia.com/nsight-visual-studio-code-edition)
- [[Sparse-formats]]
- [[Sparse matrices loaders]]

### Performance Optimizations
- [[Load balancing]]
- [[Frontier Re-sizing]]
- [[Fused Kernels]]
- [[Self-Manage Frontiers]]

### Random, weird or fun things
- [Writing sparse-matrix dense-vector multiplication using graphs](https://github.com/gunrock/essentials/discussions/71)
- [Variadic Inheritance](https://gist.github.com/neoblizz/254fc21a137346591f0b99e77b7469d2)
- [Polymorphic-Virtual (Diamond) Inheritance](https://gist.github.com/neoblizz/a61709e78a51ab7be622298f5f6fa5b4)
- [Need for custom copy constructor](https://gist.github.com/neoblizz/0a7dcebac76ab6c703d502b70e18a2e2)
- [CUDA-enabled `std::shared_ptr`](https://github.com/gunrock/gunrock/tree/main/examples/experiments/shared_ptr.cu)

## Continuous integration (CI)
- [Ubuntu`-latest`](https://github.com/gunrock/gunrock/actions/workflows/ubuntu.yml)
- [Windows`-latest`](https://github.com/gunrock/gunrock/actions/workflows/windows.yml)
- [Doxygen](https://github.com/gunrock/gunrock/actions/workflows/pages.yml)
- [Code Quality](https://github.com/gunrock/gunrock/actions/workflows/codeql-analysis.yml)