# Parameterization of the workflow
In addition to the user-provided, mandatory parameters highlighted in the `README`, the workflow holds many more options for the user to tweak the settings as desired. The parameters are defined in the `nextflow.config` and there are two main ways of adapting these:

## Via the command line
When starting a workflow, new values for specific parameters can be defined and appended to the end of the call. The pattern of doing this is the following `--parameter new_value`. Note that all values that are provided will **overwrite** the default values specified in the `nextflow.config` file.

### [Example]: Changing the read type from `ngs` to `ont`
```
nextflow run hap.nf -profile local,conda --read_type 'ont'
```

## Via the `nextflow.config`
Instead of providing the values through the command line, they can directly be adapted in the `nextflow.config` itself.

## Special Case: Illumina read quality
When running `hap.nf` with the `--read_type 'ngs'` (default), `mason_simulator` is used to simulate reads and generate `.fastq` files. This software allows the user to specify a plethora of parameters, which are not all included in the `nextflow.config`. In a case where the user wants to incorporate a parameter that is not defined, this can be done by the `mason_additional_args` parameter. Here, the user can simply define the additional flags in a string, which will later be utilized once the software is executed.

### [Example]: setting an optional parameter via the `mason_additional_args` parameter
```
nextflow run hap.nf -profile local,conda --mason_additional_args '--illumina-quality-mean-end 20'
```

In this example the `illumina-quality-mean-end` parameter is set to 20 (default: 30). Changes like these can have a significant effect on the generated results, as in this case:
Default (30)            |  Modified (20)
:-------------------------:|:-------------------------:
![default_30](https://github.com/user-attachments/assets/aeaa1fb5-1e45-4793-a65b-c87178c000a5) | ![modified_20](https://github.com/user-attachments/assets/aadf8390-899d-4c5a-bfaf-d3c21087194c)

The following Illumina-specific parameters can be additionally provided by the user:

    --illumina-error-profile-file INPUT_FILE
          Path to file with Illumina error profile. The file must be a text file with floating point numbers separated
          by space, each giving a positional error rate. Valid filetype is: .txt.

    --illumina-prob-insert DOUBLE
          Insert per-base probability for insertion in Illumina sequencing. In range [0..1]. Default: 0.00005.

    --illumina-prob-deletion DOUBLE
          Insert per-base probability for deletion in Illumina sequencing. In range [0..1]. Default: 0.00005.

    --illumina-prob-mismatch-scale DOUBLE
          Scaling factor for Illumina mismatch probability. In range [0..inf]. Default: 1.0.

    --illumina-prob-mismatch DOUBLE
          Average per-base mismatch probability in Illumina sequencing. In range [0.0..1.0]. Default: 0.004.

    --illumina-prob-mismatch-begin DOUBLE
          Per-base mismatch probability of first base in Illumina sequencing. In range [0.0..1.0]. Default: 0.002.

    --illumina-prob-mismatch-end DOUBLE
          Per-base mismatch probability of last base in Illumina sequencing. In range [0.0..1.0]. Default: 0.012.

    --illumina-position-raise DOUBLE
          Point where the error curve raises in relation to read length. In range [0.0..1.0]. Default: 0.66.

    --illumina-quality-mean-begin DOUBLE
          Mean PHRED quality for non-mismatch bases of first base in Illumina sequencing. Default: 40.0.

    --illumina-quality-mean-end DOUBLE
          Mean PHRED quality for non-mismatch bases of last base in Illumina sequencing. Default: 39.5.

    --illumina-quality-stddev-begin DOUBLE
          Standard deviation of PHRED quality for non-mismatch bases of first base in Illumina sequencing. Default:
          0.05.

    --illumina-quality-stddev-end DOUBLE
          Standard deviation of PHRED quality for non-mismatch bases of last base in Illumina sequencing. Default:
          10.0.

    --illumina-mismatch-quality-mean-begin DOUBLE
          Mean PHRED quality for mismatch bases of first base in Illumina sequencing. Default: 40.0.

    --illumina-mismatch-quality-mean-end DOUBLE
          Mean PHRED quality for mismatch bases of last base in Illumina sequencing. Default: 30.0.

    --illumina-mismatch-quality-stddev-begin DOUBLE
          Standard deviation of PHRED quality for mismatch bases of first base in Illumina sequencing. Default: 3.0.

    --illumina-mismatch-quality-stddev-end DOUBLE
          Standard deviation of PHRED quality for mismatch bases of last base in Illumina sequencing. Default: 15.0.

    --illumina-left-template-fastq INPUT_FILE
          FASTQ file to use for a template for left-end reads. Valid filetypes are: .sam[.*], .raw[.*], .gbk[.*],
          .frn[.*], .fq[.*], .fna[.*], .ffn[.*], .fastq[.*], .fasta[.*], .faa[.*], .fa[.*], .embl[.*], and .bam, where
          * is any of the following extensions: gz and bgzf for transparent (de)compression.

    --illumina-right-template-fastq INPUT_FILE
          FASTQ file to use for a template for right-end reads. Valid filetypes are: .sam[.*], .raw[.*], .gbk[.*],
          .frn[.*], .fq[.*], .fna[.*], .ffn[.*], .fastq[.*], .fasta[.*], .faa[.*], .fa[.*], .embl[.*], and .bam, where
          * is any of the following extensions: gz and bgzf for transparent (de)compression.

