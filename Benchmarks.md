# Benchmarks
this page gives an overview over the different benchmarks
## LJ-container-comparison
![image](https://user-images.githubusercontent.com/38119442/39743860-493db194-52dd-11e8-9d2a-4bb92036247f.png)

* simulation setting:
  * single-centered LJ
  * numparticles as shown
  * boxsize: 10*10*10
  * cutoff: 1
  * thus 1000 boxes for linked-cells
  * just a benchmark, thus no particle access, movement or updating of container structure
* build parameters:
  * vectorization = native (Intel(R) Core(TM) i5-6200U CPU @ 2.30GHz) so AVX2
  * no openmp, single threaded
  * release mode
  * everything else disabled
* to reproduce:
  * execute measurePerformance.sh in examples/md/