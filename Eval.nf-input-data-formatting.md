# The eval.nf input options
The _eval.nf_ variant callset evaluation workflow has two distinct and mutually exclusive parameters to provide input data. Both are explained in greater detail below.

### Input sample sheet
TODO

### Input directory
With the `--callsets_dir` parameter the user can specify a directory for the workflow to automatically detect variant callsets (VCF files). Each VCF file has to comply with the naming format `callset_<X>.vcf[.gz]`, where _\<X\>_ is the index of the corresponding truthset. Callsets can optionally be _gzip_ compressed. For example, CIEVaD comes with some test data in the `aux/ci_data/` subdirectory:
```
$ tree aux/ci_data/
aux/ci_data/
├── callset_1.vcf.gz
├── callset_2.vcf.gz
├── callset_3.vcf.gz
└── README.md
```
These callsets were generated from the NGS data of three simulated haplotypes from the _hap.nf_ workflow. Hence, the index `[1-3]` in the filenames `callset_[1-3].vcf.gz` corresponds to the index of the truthsets `results/simulated_hap[1-3].vcf`. To use the test data for _eval.nf_ the input parameter would simply look like:
```bash
nextflow run eval.nf -profile local,conda --callsets_dir aux/ci_data/
```
Here, the corresponding truthsets are assumed to be in the default location (`results` directory) and are found automatically. Tip: callsets can also be UNIX symlinks which comes in handy when dealing with larger numbers of truth- and callsets.