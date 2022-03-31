Here we provide some summary performance statistics for Blacklight, using the 2022-03-06 (commit c8064cd7) or 2022-03-16 (commit eb5e4002) versions of the code. The machines used are:

- Stellar: Princeton campus cluster, 2.9 GHz Cascade Lake (Intel Xeon Platinum 8268), 96 cores per node.
- Tiger: Princeton campus cluster, 2.4 GHz Skylake (Intel Xeon Gold 6148), 40 cores per node.
- Stampede2-SKX: TACC/XSEDE cluster, 2.1 GHz Skylake (Intel Xeon Platinum 8160), 48 cores per node.
- Stampede2-KNL: TACC/XSEDE cluster, 1.4 GHz Knights Landing (Intel Xeon Phi 7250), 68 cores per node.

On Stellar, Blacklight is compiled with `icpc` 2021.1.2; in the other cases it is compiled with `icpc` 19.1.1.217.

### Strong scaling

Here we trace a 256<sup>2</sup> polarized image from a 77&nbsp;&times;&nbsp;64&nbsp;&times;&nbsp;128 Athena++ dump, varying the `num_threads` input parameter. We use typical choices for the camera and integrator.

[<img src="images/scaling_strong.png" alt="rays per thread-second as a function of number of threads" width="50%">](images/scaling_strong.png)

The single-threaded performance values are 790 (Stellar), 727 (Stampede2-SKX), 528 (Tiger), and 94 (Stampede2-KNL) rays per thread-second. Ideally the lines would be flat; improving multithreaded performance is [[Work in Progress]].

### Resolution scaling

Here we trace polarized images of variable sizes from a 77&nbsp;&times;&nbsp;64&nbsp;&times;&nbsp;128 Athena++ dump, using 4 threads.

[<img src="images/scaling_resolution.png" alt="rays per thread-second as a function of image resolution" width="50%">](images/scaling_resolution.png)

The 32<sup>2</sup> performance values are 535 (Stellar), 496 (Stampede2-SKX), 371 (Tiger), and 67 (Stampede2-KNL) rays per thread-second.

### Comparison to ipole

Here we trace a 256<sup>2</sup> polarized image from a 288&nbsp;&times;&nbsp;128&nbsp;&times;&nbsp;128 iharm3D dump, varying the number of threads used. This is done on Stellar with both Blacklight and ipole, the latter compiled with `gcc` 8.5.0. ipole was chosen as a common ray tracer that is easy to run with iharm3D data; other ray tracers may be added in the future. Settings for both codes were chosen to match one another and to be reasonable.

[<img src="images/scaling_code.png" alt="ray-samples per thread-second as a function of number of threads" width="50%">](images/scaling_code.png)

With 1/48/96 threads, the ratio of Blacklight's performance to ipole's performance is 3.37/1.00/0.75. The ipole numbers might well improve if that code were run by someone more experienced with it.