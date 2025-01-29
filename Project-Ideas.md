# Project Ideas

This page lists Project Ideas that may or may not be pursued. If you want to work on something, have a plan on how to expand a listed idea, or want to suggest a completely new idea contact the project owners.

How to read this document:
* If something is marked as **[POSSIBLE THESIS]** the topic is more or less open for grabs.
* If the topic is **[RESERVED]** it is currently reserved for someone.
* Anything else needs further input.

## Performance modeling

## Algorithms

### Container
* Sorted Neighbor Algorithms:
  * ToDo: Check what is already implemented in AutoPas
  * Reference Containers: Sort particles by cells or similar. When sorting happens in-place memory allocation should be ok-ish-er
  * Pseudo Verlet Lists paper -> Cell-based, sort for cell interaction, for every particle store start/stop index
  * Look at different sorting algorithms
  * in-place sorting
  * [Issues can be found here](https://github.com/AutoPas/AutoPas/projects/2)

* **[MORE INPUT NEEDED]** Verlet Lists via Bitmask
  * Based on Linked Cells
  * Instead of neighbor lists have a bitmask which neighbors are "within the list (cutoff + skin)"
  * Advantage: contiguous memory access on all particles
  * Tradeoff: needs to iterate over all particles (like LC) but distance calculations need to be only done for things marked by the bitset (like VL)

* **[MORE INPUT NEEDED]** Other Tree based container
  * There already exists a working Octree Container
  * Optimize existing Octree implementation
  * [Ball Tree](https://en.wikipedia.org/wiki/Ball_tree) -> How to find "dimension of greatest spread" efficiently?
  * [M-Tree](https://en.wikipedia.org/wiki/M-tree)

* **[MORE INPUT NEEDED]** Reference Container style for all containers 
  * Could lead to more efficient conversion between containers
  * Depends on further investigation of LCR

* **[MORE INPUT NEEDED]** Performance analysis and optimization
  * for_each instead of iterators -> #434
  * Look for arbitrary inefficiencies and resolve them
  * Issues: [#434](https://github.com/AutoPas/AutoPas/issues/434) [#321](https://github.com/AutoPas/AutoPas/issues/321)

* **[POSSIBLE THESIS]** Investigation into Verlet-Cluster-Lists (VCL)
  * Performance analysis
  * Build clusters via (Oct)ree?
  * Issues: ~[#396](https://github.com/AutoPas/AutoPas/issues/396)~ ~[#574](https://github.com/AutoPas/AutoPas/issues/574)~ [#437](https://github.com/AutoPas/AutoPas/issues/437)

* **[RESERVED]** Improvements to Verlet Lists <!-- Contact: Sam -->
  * Use average flow of simulations to reduce number of rebuilds for simulations with overall flows.
    * Cell management might be tricky.
  * Move particles which move too fast to the buffer (so outside our standard container logic). Processing these particles will be slower but might allow for a few more iterations before we need to rebuild and could be faster overall. Will need a good metric for when to rebuild based on size of buffer.
  * Look at reviving partially rebuilding neighbor lists (https://mediatum.ub.tum.de/node?id=1720413&change_language=en)

* **[RESERVED]** Hierarchical Grids as Container <!-- Contact: Sam -->
  * Implement the hierarchical grids from MercuryDPM
    * https://doi.org/10.1007/s40571-014-0020-9
    * https://doi.org/10.1016/j.cpc.2011.12.019
    * https://research.utwente.nl/en/publications/a-study-on-the-influence-of-the-particle-packing-fraction-on-the-
  * Investigate the algorithm, including which parameters would benefit from AutoPas' algorithm selection.
  * Investigate applying our colour-based traversals to this container.

### Parallelization

* **[MORE INPUT NEEDED]** Verlet Cluster Lists C04 <!-- Contact: Sam -->
  * Implement a 2D version of our Linked Cells C08 traversal for the towers of verlet cluster lists

### Vectorization

* **[POSSIBLE THESIS]** Functor as lambda
  * Might need some previous thought on how to actually do that.
  * ~replace iterators with `AutoPas::for_each`~ Done
  * SoA generation from AoS on the fly by shuffling. [Relevant article](https://web.archive.org/web/20150901184738/https://software.intel.com/en-us/articles/3d-vector-normalization-using-256-bit-intel-advanced-vector-extensions-intel-avx/)
  * Permutations
  * Multi-centered Molecules

* **[POSSIBLE THESIS]** Performance Portable functors <!-- Contact: Sam -->
  * Follow-up project to Guided Research/Paper by Luis Gall (https://mediatum.ub.tum.de/node?id=1759713&change_language=en)
  * The paper investigated different vectorisation patterns. E.g. With AVX512, we have 8 doubles in vector registers. The paper questioned whether it is best to interact one particle from SoA 1 with 8 other particles from SoA 2 (denote 1x8)? Or 2x4 or 4x2 or 8x1? By best, this could mean fastest or more energy efficient.
  * Some follow-up questions:
    * The paper considered applying the patterns globally. Could this be improved by applying them on a cell-interaction by cell-interaction basis?
    * Some patterns were not considered. E.g.
      * Not filling the entire register e.g. 1x4
      * Applying permutations. E.g. 8x8 with the second register being rotated 8 times
    * Extensions to Verlet Lists were not considered (this would require a significant amount of work)
    * Comparisons between the patterns on different architectures e.g. old AVX2 or SVE.
    * There may be some pipelining benefits to manually overlapping some loops (see LJFunctorSVE.h). Invesitgate if there is benefit to doing this and if this should also be tuned.

## AutoTuning

* **[MORE INPUT NEEDED]** Precision Comparisons-> Tuning?

* **[POSSIBLE THESIS]** Reinforcement Learning
  * Follow-up to an old Bachelor's thesis (https://mediatum.ub.tum.de/node?id=1689703&change_language=en)

* **[POSSIBLE THESIS]** Develop microbenchmarking framework to tuning some components of AutoPas that shouldn't be tuned during the simulation (e.g. use of sorting in Linked Cells)
  * Look at existing software and see what can be used for AutoPas
    * E.g. Kernel Tuner, Google Benchmark
  * Framework should be easily extendible

* **[RESERVED]** Descion Trees / Random Forests as tuning strategy <!-- Contact: Sam -->
  * Descion Trees which learn relationships from scenario based components to optimal algorithms.
  * As a start, the live info can be used as the input. But potentially other inputs would be better
  * The big difficulty is not learning a DT/RF but how to design the data for the input

* **[RESERVED]** Skip configuration which take too long during tuning. <!-- Contact: Sam -->
  * See #673 https://github.com/AutoPas/AutoPas/issues/673
  * Skip configurations taking too long.
  * This would have to be based on some estimate for how slow a configuration is (e.g. skip is 50% worse than current best config) gathered after at least one/two iteration(s)
  * We could also abort during iterations if too slow (i.e. that it would be faster to reset forces and use another config). Would require a mechanic to reset forces so we would have to see a significant advantage from doing this to be worth the abortion mechanism.
  * Could be improved with better metrics for the estimation based on some statistical analysis (could be an IDP with a statistics focus)


## Software Design

## MD-Flexible / Molecular Dynamics Library
* **[Possible Thesis]** New N-Body Simulation Types
  * Extend MD-Flexible to SPH -> other functors and particles 
  * Extend MD-Flexible to DEM -> new functors and particles
    * There already exists a DEM Variant that might need updating: https://github.com/TheH0bbit/AutoPas_DEM
  * Other time integration methods
  * Generate an executable for each simulation type from one code-base

* **[POSSIBLE THESIS, High Priority]** Improving MPI Load Balancing in md-flexible
  * Investigate load-balancing methods/libraries in literature and those currently existing in AutoPas
  * Investigate different computation load metrics
  * investigate improving the MPI communication and halo exchange

* **[Reserved]** Implement the electrostatic (& Dipole/Quadrupole) forces <!-- Contact: Sam -->
  * Implement these forces for simple single-site molecules
  * Optimise these force kernels
  * Extend the forces to multi-site molecules

* **[RESERVED]** r-RESPA multiple timestepping for Lennard-Jones with different cutoffs and its impact on AutoPas' algorithmic choices
  * Implement the r-RESPA multiple time-stepping method such Lennard-Jones forces are calculated frequently with short cutoffs and infrequently with long cutoffs in md-flexible
  * Potentially:
    * AutoPas uses the longer cutoff for internal algorithms. Actually LJ Functor can be called with different cutoffs, provided shorter than AutoPas' internal cutoff. 
    * AutoPas uses the shorter cutoff by default. Then, when the longer cutoff is used, either
      * Rebuild the entire data structure (probably best to force Linked Cells).
      * Use AutoPas' region iterators
      * Something else?
    * AutoPas uses the shorter cutoff, but short cutoff + skin >= long cutoff. Immediately after rebuilding containers, the data structure will be able to calculate the long cutoff force without missing interactions. So force rebuilds whenever doing the long cutoff force.
  * Compare some of the above methods, or think of a good reason why they aren't suitable and worth exploring.
  * How do you stop the different length cutoff calls from messing with AutoPas' algorithm-selection?
  * How does the use of the r-RESPA method affect the algorithm choice?

## Misc

* **[POSSIBLE THESIS]** Integration of AutoPas into GROMACS/for use with the simulation of bio-molecules <!-- Contact: Sam -->
  * This would be a hard thesis topic, and so I would need to see good grades or a strong evidence of good software development
  * Integrate AutoPas into GROMACS so we can simulate bio-molecules
  * If this proves infeasible, design a bio-molecular simulator from scratch


