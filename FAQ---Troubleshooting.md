1. Q: _The execution of the benchmark pipeline is extremely slow, why?_ <br> A: The individual computational tasks the pipeline has to do should not take very long, i.e. they are all a matter of seconds for small virus genomes like SARS-Cov-2. However, the first execution of the benchmark pipeline might takes a bit additional time (order of few minutes). That is because many computational tasks require specific software packages. The workflows use conda dependency management to download and build these software packages in the background and this takes some time. Reruns or runs with different parameter sets should start and run much faster.

2. Q: _How do I set an estimated genome coverage for the NGS read simulation?_ <br> A: The genome coverage is set via the number of fragments that reads are simulated from, that is essentially the number of read pairs that are simulated. Hence, you can calculate the expected genome coverage _C_ using the following formula: `C = (2 * NB_FRAGS * avg_read_length) / genome size`. You have to determine the _genome size_ from your reference fasta file. _NB\_FRAG_ and _avg\_read\_length_ are parameters you can specify.

3. Q: _How do I set an estimated genome coverage for the Nanopore read simulation?_ <br> A: The formula is similar to what is explained in answer (2): `C = (NB_READS * MEDIAN_LENGTH) / genome size`. You have to determine the _genome size_ from your reference fasta file. _NB\_FRAG_ and _MEDIAN\_LENGTH_ are parameters you can specify.


<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)