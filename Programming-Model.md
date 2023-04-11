# Programming Model

This page describes the programming model we use in Gunrock.

Gunrock targets graph computations that are generally expressed as "iterative convergent processes". By "iterative," we mean operations that may require running a series of steps repeatedly; by "convergent," we mean that these iterations allow us to approach the correct answer and terminate when that answer is reached. Many graph-computation programming models target a similar goal.

Many of these programming models focus on sequencing steps of _computation_.  Gunrock differs from these programming models in its focus on _manipulating a data structure_. We call this data structure a _frontier_ of vertices or edges. **The frontier represents the subset of vertices or edges that is actively participating in the computation.** Gunrock operators input one or more frontiers and output one or more frontiers.

![Bulk-Synchronous Programming Model](https://i.imgur.com/2HccnAV.jpg)

Generically, graph operations can often be expressed via a _push_ abstraction (graph elements "push" local private updates into a shared state) or a _pull_ abstraction (graph elements "pull" updates into their local private state) ([Besta et al. publication on push-vs.-pull, HPDC '17](https://htor.inf.ethz.ch/publications/index.php?pub=281)). Gunrock's programming model supports both of these abstractions. (For instance, Gunrock's direction-optimized Breadth-First Search (BFS) and PageRank (PR) support both push and pull BFS phases. [Mini-Gunrock](https://github.com/gunrock/mini) supports pull-based BFS and PR.) Push-based approaches may or may not require synchronization (such as atomics) for correct operation; this depends on the primitive. Gunrock's idempotence optimization (within its BFS implementation) is an example of a push-based primitive that does not require atomics.