# Haplotype simulation
### Input data
* Reference genome - A reference genome in FASTA file format. Optionally with a corresponding FASTA index (FAI) within the same folder, will be created otherwise.
### Output data
* `data/simulated_hap<idx>/simulated.fasta` - A synthetic copy of the reference (haplotype) including SNPs and indels.
* `data/simulated_hap<idx>/simulated.vcf` - The set of synthetic variants (ground truth) that were added to the haplotype sequence w.r.t. the reference.
* `data/simulated_hap<idx>/simulated.normalized.sorted.vcf.gz` - The ground truth again but formatted and sorted.
* `data/simulated_hap<idx>/simulated.normalized.sorted.vcf.gz.tbi` - An index file of the ground truth.
### Minimal working example (using parameters)
```
python cievad.py hap -r /path/to/my/reference.fasta
```
This will create ten (default `-n`) samples within the `data` folder and stores your selected parameters in a configuration file within the `configs` folder.

# NGS reads simulation
### Input data
* This module automatically detects the FASTA files of the synthetic haplotype sequences from the `hap` module.
### Output data
* `data/simulated_hap<idx>/simulated.ngs.R1.fastq` - The file with forward oriented synthetic NGS reads.
* `data/simulated_hap<idx>/simulated.ngs.R2.fastq` - The file with reverse oriented synthetic NGS reads, corresponding mates of R1.
### Minimal working example (using parameters)
```
python cievad.py ngs
```
This command will create synthetic NGS reads for each sample within the `data` folder.

# NGS reads simulation using synthetic amplicon sequences


# Long-reads simulation


# Variant evaluation





<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)