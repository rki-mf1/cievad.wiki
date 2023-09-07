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


# NGS reads simulation using synthetic amplicon sequences


# Long-reads simulation


# Variant evaluation





<br>
<br>

[Back to ToC](https://github.com/rki-mf1/imsmp-variant-calling-benchmark/wiki)