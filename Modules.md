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
This command will create ten (default `-n`) samples within the `data` folder and stores your selected parameters in a configuration file within the `configs` folder.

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
This command will create synthetic NGS reads for each sample within the `data` folder and stores your selected parameters in a configuration file within the `configs` folder.

# NGS reads simulation using synthetic amplicon sequences
### Input data
* Reference genome - A reference genome in FASTA file format. Optionally with a corresponding FASTA index (FAI) within the same folder, will be created otherwise.
* Primers - Primer coordinates in BED file format. This file complies with the samtools definition for primer BED files but does not allow alternative primers in a pair. For more details please read the corresponding section of the [_amplisim_](https://github.com/rki-mf1/amplisim#input-and-output) amplicon simulator description.
### Output data
* `data/simulated_hap<idx>/amplicons.fa` - The file with synthetic amplicon sequences from the given reference genome.
* `data/simulated_hap<idx>/simulated.amplicon.ngs.R1.fastq` - The file with forward oriented synthetic NGS reads.
* `data/simulated_hap<idx>/simulated.amplicon.ngs.R2.fastq` - The file with reverse oriented synthetic NGS reads, corresponding mates of R1.
### Minimal working example (using parameters)
```
python cievad.py ampli -r /path/to/my/reference.fasta -p /path/to/my/primers.bed
```
This command will create synthetic amplicon sequences and NGS reads for each sample within the `data` folder and stores your selected parameters in a configuration file within the `configs` folder.

# Long-reads simulation
### Input data
* This module automatically detects the FASTA files of the synthetic haplotype sequences from the `hap` module.
### Output data
* `data/simulated_hap<idx>/simulated.nanopore_aligned_reads.fasta` - The file with aligned synthetic ONT long-reads.
* `data/simulated_hap<idx>/simulated.nanopore_unaligned_reads.fasta` - The file with unaligned synthetic ONT long-reads.
* `data/simulated_hap<idx>/simulated.nanopore_aligned_error_profile` - The file with error profiles of the simulated synthetic long-reads.
### Minimal working example (using parameters)
```
python cievad.py nano
```
This command will create synthetic long-reads for each sample within the `data` folder and stores your selected parameters in a configuration file within the `configs` folder.

# Variant evaluation





<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)