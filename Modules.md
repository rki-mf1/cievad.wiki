## Haplotype simulation
The haplotype simulation feature generates copies of your provided reference genome with random short genomic variants (SNPs and indels).
The modules `config-hap-simu` and `run-hap-simu` are the building blocks of that feature.
The two minimal commands to generate simulated haplotypes are:
```
python scripts/pythonUI/vc_benchmark.py config-hap-simu </path/to/repository/root/dir> </path/to/a/reference/genome.fasta>
python scripts/pythonUI/vc_benchmark.py run-hap-simu
```
Upon a successful run these commands generate for each sample (under `data/simulated_hap<N>/`) a simulated haplotype sequence (`simulated.fasta`), and files documenting the variants compared to the reference (`simulated.normalized.sorted.vcf.gz` and `simulated.normalized.sorted.vcf.gz.tbi`). 


## NGS reads simulation
The NGS reads simulation feature generates Illumina-style whole-genome NGS reads of your simulated haplotype sequences.
The modules `config-ngs-simu` and `run-ngs-simu` are the building blocks of that feature.
The two minimal commands to generate NGS reads are:
```
python scripts/pythonUI/vc_benchmark.py config-ngs-simu </path/to/repository/root/dir>
python scripts/pythonUI/vc_benchmark.py run-ngs-simu
```
Upon a successful run these commands generate for each sample (under `data/simulated_hap<N>/`) two files containing the forward and reverse strand NGS reads (`simulated.ngs.1.fastq` and `simulated.ngs.2.fastq`). 


