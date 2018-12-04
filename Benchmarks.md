# Benchmarks
this page gives an overview of the different benchmarks
## LJ-container-comparison
### Without OpenMP:
<img width="600" src="https://user-images.githubusercontent.com/2656700/49452175-f500b780-f7e0-11e8-9c95-0111295087f3.png">

### With OpenMP (8 Threads):
<img width="600" src="https://user-images.githubusercontent.com/2656700/49452177-f500b780-f7e0-11e8-8319-347012000057.png">


### Configuration

* Revision: [321758c](https://github.com/AutoPas/AutoPas/tree/321758ca78f8fd005b78d21380b45e9ebd6f7aae)
* simulation setting:
  * single-centered LJ
  * numparticles as shown
  * boxsize: 10x10x10
  * cutoff: 1
  * thus 1000 (+728 halo) cells for linked-cells
  * just a benchmark, thus no particle access, movement or updating of container structure
* build parameters:
  * vectorization = native (Intel(R) Core(TM) i5-6200U CPU @ 2.30GHz) so AVX2
  * release mode
  * everything else disabled
* to reproduce:
  * look into examples/md-flexible/ ...
  * execute measurePerformance.sh [path/to/md-felxible]
  * plot via plotScript.gp

## sph container comparison
(as of https://github.com/AutoPas/AutoPas/pull/66/commits/971b92caecd3a00b2ac9ffad1170dbdf3be51c82)
![image](https://user-images.githubusercontent.com/38119442/42074473-713610b8-7ba7-11e8-8550-929565e8e355.png)
![image](https://user-images.githubusercontent.com/38119442/42074476-761f391a-7ba7-11e8-88fb-d3b1219aec9c.png)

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