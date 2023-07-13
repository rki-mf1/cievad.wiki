1. Q: _The execution of the benchmark pipeline is extremely slow, why?_ <br> A: The individual computational tasks the pipeline has to do should not take very long, i.e. they are all a matter of seconds for small virus genomes like SARS-Cov-2. However, the first execution of the benchmark pipeline might takes a bit additional time (order of few minutes). That is because many computational tasks require specific software packages. To keep the user from manually installing and maintaining these software packages we ship description files for conda environments. These conda environments are build once during the first ever execution of the workflows and this takes some time. Reruns or runs with different parameter sets should start and run much faster.

2. Q: _How do I set an estimated genome coverage for the NGS read simulation?_ <br> A: The genome coverage is set via the number of fragments that reads are simulated from, that is essentially the number of read pairs that are simulated. Hence, you can calculate the expected genome coverage _C_ using the following formula: `C = (2 * NB_FRAGS * avg_read_length) / genome size`. The default _avg\_read\_length_ is set to 150bp. You have to determine the _genome size_ from your reference fasta file. _NB\_FRAG_ is a parameter you specify with the command line interface.

3. Q: _How do I set an estimated genome coverage for the Nanopore read simulation?_ <br> A: The formula is similar to what is explained in answer (2): `C = (NB_READS * MEDIAN_LENGTH) / genome size`. You have to determine the _genome size_ from your reference fasta file. _NB\_FRAG_ and _MEDIAN\_LENGTH_ are parameters you specify with the command line interface.


<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)