# Benchmarks
this page gives an overview of the different benchmarks
## LJ-container-comparison
![image](https://user-images.githubusercontent.com/38119442/39743860-493db194-52dd-11e8-9d2a-4bb92036247f.png)

* simulation setting:
  * single-centered LJ
  * numparticles as shown
  * boxsize: 10x10x10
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

## sph container comparison

![image](https://user-images.githubusercontent.com/38119442/42009623-29eb629e-7ac6-11e8-9369-3659a7aadc67.png)
![image](https://user-images.githubusercontent.com/38119442/42009633-2f24c8e0-7ac6-11e8-8840-4343dbfaed3e.png)

* simulation setting:
  * sph particles
  * numparticles as shown
  * boxsize: 0.15 x 0.15 x 0.15
  * cutoff: 0.03
  * thus 125 boxes for linked-cells
  * just a benchmark, thus no particle access, movement or updating of container structure
  * verlet: rebuilds every 10 steps, skin = 0
  * verlet-rebuild: rebuilds every 5 steps, skin = 0.1*cutoff
* build parameters:
  * vectorization = native (Intel(R) Core(TM) i5-6200U CPU @ 2.30GHz) so AVX2
  * no openmp, single threaded
  * release mode
  * everything else disabled
* to reproduce:
  * execute measurePerf.sh in examples/sphDiagramGeneration/