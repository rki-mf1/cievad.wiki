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
The NGS reads simulation feature generates Illumina-style reads across the entire range of your simulated haplotype sequences.
The modules `config-ngs-simu` and `run-ngs-simu` are the building blocks of that feature.
The two minimal commands to generate NGS reads are:
```
python scripts/pythonUI/vc_benchmark.py config-ngs-simu </path/to/repository/root/dir>
python scripts/pythonUI/vc_benchmark.py run-ngs-simu
```
Upon a successful run these commands generate for each sample (under `data/simulated_hap<N>/`) two files containing the forward and reverse strand NGS reads (`simulated.ngs.1.fastq` and `simulated.ngs.2.fastq`). 


## Nanopore long-reads simulation
The Nanopore reads simulation feature generates Oxford Nanopore Technologies-style long-reads across the entire range of your simulated haplotype sequences.
The modules `config-nanopore-simu` and `run-nanopore-simu` are the building blocks of that feature.
The two minimal commands to generate long-reads reads are:
```
python scripts/pythonUI/vc_benchmark.py config-nanopore-simu </path/to/repository/root/dir>
python scripts/pythonUI/vc_benchmark.py run-nanopore-simu
```
Upon a successful run these commands generate for each sample (under `data/simulated_hap<N>/`) two files containing the long-reads (`simulated.nanopore_aligned_reads.fasta`) and their error profile (`simulated.nanopore_aligned_error_profile`).


## Variant evaluation (using VCF files)
The variant evaluation feature evaluates the agreement of any given variant callset in VCF format with the true simulated variants (see step _haplotype simulation_).
The modules `config-eval` and `run-vcf-eval` are the building blocks of that feature.
The two minimal commands to generate long-reads reads are:
```
python scripts/pythonUI/vc_benchmark.py config-eval </path/to/repository/root/dir>
python scripts/pythonUI/vc_benchmark.py run-vcf-eval
```
Upon a successful run these commands generate for each sample (under `data/simulated_hap<N>/`) a reformatted callset (`callset.normalized.sorted.vcf.gz`), variant calling metrics (`eval.picard.variant_calling_detail_metrics` and `eval.picard.variant_calling_summary_metrics`) as well as a joint performance report across all simulated haplotypes under `results/variant_calling_summary_ngs`. <br>
Mind that, state-of-the-art, the variant evaluation pipeline requires the variant callsets (one per simulated haplotype) to be present in the corresponding data folders, as actual data or symbolic link.
I.e. the data folder of each sample has to contain a compressed VCF file, like `data/simulated_hap<N>/callset.vcf.gz`.
The strict naming convention is likely going to be eased in future releases.
The callset VCF does not necessarily need to be sorted or indexed, this is done anyway by the internal reformatting.

<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)