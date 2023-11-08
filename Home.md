This application is CUDA implementation of the probabilistic version of the construction of the Centroidal Voronoi Tessellation (CVT).

Please refer to [Ju, Lili, Qiang Du, and Max Gunzburger. "Probabilistic methods for centroidal Voronoi tessellations and their parallel implementations." Parallel Computing 28.10 (2002): 1477-1500.] for the detailed description of the algorithm.

You can execute the program by

```
./exe [arg1] [arg2] [arg3]
```

* [arg1] is for the number of CVT points ('ref' points in the code) you want to generate.
* [arg2] is for the number of random nodes ('query' points in the code) you want to use in the approximation of the CVT. Note that [arg2] means the 'ratio' to [arg1]. For example, if you put 100 in [arg1] and 1,000 in [arg2], you will generate 100 CVT points generated based on the randomly sampled 100,000 nodes per each iteration.
* [arg3] is for the number of iterations.

In most cases, 1,000 [arg2] works well in most cases.

Following is an example of `./exe 10000 1000 1000`. So it will generate 10,000 CVT points with 10,000,000 randomly sampled nodes per each iteration, and in total 1,000 iterations will be repeated. We can see that the randomly initialized CVT points gets ordered as the iteration goes on.

![image](https://github.com/sangjun11316/centroidal_voronoi_tessellation_for_circle/assets/47601841/841aa70f-b1d3-4d39-b212-b6007bcc0b16)

After execution, you will get a sets of files
* points_ref.dat - Generated CVT points. Most of the users will only interested in this file.
* points_query.dat - Sample points used in the last iteration. Could be used in some visualizations.
* area_ref.dat - Contains the approximated area of the generated CVT points.
* knn_query.dat - Contains kNN search results. Could be used in some visualizations.
* energy.dat - Measure of the quality of the CVT points.

Using `gnuplot`, `plot "energy.dat"`, you can check the convergence of the CVT points per iterations. In the following plot, we can see that the energy nicely converges as the iteration proceeds.

![image](https://github.com/sangjun11316/centroidal_voronoi_tessellation_for_circle/assets/47601841/20d24884-7447-401d-83d6-892224daf2c8)

If you run `postproc.py` at the directory where you stored the above files, you can generage VTK files which greatly ease the inspection by eyes.
* vtk_ref.vtk
* vtk_query.vtk

![cvt_sjlee](https://github.com/sangjun11316/centroidal_voronoi_tessellation_for_circle/assets/47601841/00576171-dc79-4175-bc7b-2546e81ff14f)

If we enlarge the view enough, we can see nice CVT structures as follows.

![image](https://github.com/sangjun11316/centroidal_voronoi_tessellation_for_circle/assets/47601841/708ad2ef-c662-43d9-86d4-dd70f2216c71)

