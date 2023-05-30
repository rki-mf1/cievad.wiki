1. Q: _The execution of the benchmark pipeline is extremely slow, why?_ <br> A: The individual computational tasks the pipeline has to do should not take very long, i.e. they are all a matter of seconds for small virus genomes like SARS-Cov-2. However, the first execution of the benchmark pipeline will take a few additional minutes. That is because many computational tasks require specific software packages. To keep the user from manually installing and maintaining these software packages we ship description files for conda environments. These conda environments are build once during the first ever execution of the pipeline and this takes some time. Reruns or runs with different parameter sets should start and run much faster.



<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)