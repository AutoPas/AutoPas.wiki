# Project Ideas

This page lists Project Ideas that may or may not be pursued. If you want to work on something, have a plan on how to expand a listed idea, or want to suggest a completely new idea contact the project owners.

How to read this document:
* If something is marked as **[POSSIBLE THESIS]** the topic is more or less open for grabs.
* If the topic is **[RESERVED]** it is currently reserved for someone.
* Anything else needs further input.

## Performance modeling

## Algorithms

### Container
* **[POSSIBLE THESIS]** Investigation into Verlet-Cluster-Lists (VCL)
  * Performance analysis
  * Build clusters via (Oct)ree?
  * Issues: ~[#396](https://github.com/AutoPas/AutoPas/issues/396)~ ~[#574](https://github.com/AutoPas/AutoPas/issues/574)~ [#437](https://github.com/AutoPas/AutoPas/issues/437)

* **[RESERVED]** Improvements to Verlet Lists <!-- Contact: Sam -->
  * Use average flow of simulations to reduce number of rebuilds for simulations with overall flows.
    * Cell management might be tricky.
  * Move particles which move too fast to the buffer (so outside our standard container logic). Processing these particles will be slower but might allow for a few more iterations before we need to rebuild and could be faster overall. Will need a good metric for when to rebuild based on size of buffer.
  * Look at reviving partially rebuilding neighbor lists (https://mediatum.ub.tum.de/node?id=1720413&change_language=en)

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

* **[POSSIBLE THESIS]** Develop microbenchmarking framework to tuning some components of AutoPas that shouldn't be tuned during the simulation (e.g. use of sorting in Linked Cells)
  * Look at existing software and see what can be used for AutoPas
    * E.g. Kernel Tuner, Google Benchmark
  * Framework should be easily extendible

## Software Design

## MD-Flexible / Molecular Dynamics Library
* **[Possible Thesis]** New N-Body Simulation Types
  * Extend MD-Flexible to SPH -> other functors and particles 
  * Extend MD-Flexible to DEM -> new functors and particles
    * There already exists a DEM Variant that might need updating: https://github.com/TheH0bbit/AutoPas_DEM
  * Other time integration methods
  * Generate an executable for each simulation type from one code-base

* **[POSSIBLE THESIS, High Priority]** Improving MPI in md-flexible
  * investigate improving the MPI communication and halo exchange

* **[Reserved]** Implement the electrostatic (& Dipole/Quadrupole) forces <!-- Contact: Sam -->
  * Implement these forces for simple single-site molecules
  * Optimise these force kernels
  * Extend the forces to multi-site molecules

## Misc

* **[POSSIBLE THESIS]** Integration of AutoPas into GROMACS/for use with the simulation of bio-molecules <!-- Contact: Sam -->
  * This would be a hard thesis topic, and so I would need to see good grades or a strong evidence of good software development
  * Integrate AutoPas into GROMACS so we can simulate bio-molecules
  * If this proves infeasible, design a bio-molecular simulator from scratch


