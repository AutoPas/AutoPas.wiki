# Project Ideas

This page lists Project Ideas that may or may not be pursued. If you want to work on something, have a plan on how to expand a listed idea, or want to suggest a completely new idea contact the project owners.

How to read this document:
* If something is marked as **[POSSIBLE THESIS]** the topic is more or less open for grabs.
* If the topic is **[RESERVED]** it is currently reserved for someone.
* Anything else needs further input.

## Performance modeling

## Algorithms

### Container
* **[RESERVED<!--Johannes S-->]** Space-Adaptive Container
  * e.g. Linked Cells with irregular grid (octree?)
  * needs custom parallelization strategies

* **[RESERVED<!--Jonas-->]** Sorted Neighbor Algorithms:
  * Reference Containers: Sort particles by cells or similar. When sorting happens in-place memory allocation should be ok-ish-er
  * Pseudo Verlet Lists paper -> Cell-based, sort for cell interaction, for every particle store start/stop index
  * Look at different sorting algorithms
  * in-place sorting
  * [Issues can be found here](https://github.com/AutoPas/AutoPas/projects/2)

* **[MORE INPUT NEEDED]** Reference Container style for all containers 
  * Could lead to more efficient conversion between containers
  * Depends on further investigation of LCR

* **[RESERVED<!--Tobias-->]** Performance analysis and optimization
  * for_each instead of iterators -> #434
  * Look for arbitrary inefficiencies and resolve them
  * Issues: [#434](https://github.com/AutoPas/AutoPas/issues/434) [#321](https://github.com/AutoPas/AutoPas/issues/321)

* **[POSSIBLE THESIS]** Investigation into VCL
  * Performance analysis
  * Build clusters via Octree

### Parallelization

### Vectorization

* **[POSSIBLE THESIS]** Intrinsics Wrappers
  * Rewrite LJFunctorAVX with an intrinsic wrapper library
  * Check if there is one that also covers ARM

* **[RESERVED<!--Ludwig via Kokkos-->]** Functor as lambda
  * replace iterators with `AutoPas::for_each`
  * SoA generation from AoS on the fly by shuffling. [Relevant article](https://software.intel.com/en-us/articles/3d-vector-normalization-using-256-bit-intel-advanced-vector-extensions-intel-avx)
  * Permutations
  * Multi-centered Molecules

* **[RESERVED<!--evtl Tobias via Performance Analysis-->]** Efficient VCL
  * Issues: [#396](https://github.com/AutoPas/AutoPas/issues/396) [#574](https://github.com/AutoPas/AutoPas/issues/574) [#437](https://github.com/AutoPas/AutoPas/issues/437)

## AutoTuning

* **[MORE INPUT NEEDED]** Reinforcement learning

* **[MORE INPUT NEEDED]** Precision Comparisons-> Tuning?

* **[RESERVED<!--Johannes Kroll-->]** MPI-Parallel Tuning strategies on inhomogeneous scenarios
  * Issues: [#410](https://github.com/AutoPas/AutoPas/issues/410)
  * Find a metric to judge the similarity of subdomains
  * Group tuning of similar subdomains
  * Normalize tuning results of all subdomains and apply knowledge to others

* **[POSSIBLE THESIS]** Hierarchical tuning
  * Create a tuning strategy that represents configurations as a hierarchical structure
  * Tuning via decision Trees
  * Fuzzy logic (?)
  * If applicable map the hierarchical format on existing strategies.
  * Issues: [#557](https://github.com/AutoPas/AutoPas/issues/557) [#426](https://github.com/AutoPas/AutoPas/issues/426)

* **[MORE INPUT NEEDED]** More sophisticated extrapolation algorithms
  * Currently predictive-tuning uses regression or some form of Newton or Lagrange polynomial.
  * Look at things like e.g. Richardson Extrapolation
  * Analyse behavior in different changing scenarios: linear (e.g. Spinodal Decomposition), chaotic (exploding liquid), oscillating (???)

## Software Design

### MD-Flexible
* **[RESERVED<!--Raphael-->]** New N-Body Simulation Types
  * Extend MD-Flexible to SPH -> other functors and particles
  * Extend MD-Flexible to DEM -> new functors and particles
  * Other time integration methods
  * Generate an executable for each simulation type.

* **[RESERVED<!--Jacky-->]** MD-Flexible MPI Parallel
  * Regular Domain Decomposition
  * Simple Load Balancing (Diffusive -> ALL?)