## Haplotype simulation
The haplotype simulation workflow `scripts/snakemake-ci/Snakemake.simu` requires the following configuration file `scripts/snakemake-ci/snake_config_simu.yaml`:
```
HEAD_DIR:
   <path-to-this-dir>
REF:
   <path-to-my-reference>
SAMPLES:
   - "001"
   - "002"
   - "003"
   - "004"
   - "005"
```
You may add as many samples as required. The `HEAD_DIR` refers to the top level folder of this repository.

## Evaluating variant calls
The variant evaluation workflow `scripts/snakemake-ci/Snakemake.eval.readbased` for CovPipe2 using its VCF file requires the following configuration file `scripts/snakepipe-ci/snake_config_eval_readbased.yaml`:
```
HEAD_DIR:
   <path-to-this-dir>
SAMPLES:
   - "001"
   - "002"
   - "003"
   - "004"
   - "005"
RESULTS_DIR:
   <path-to-CovPipe2-results-dir>
```
You may add as many samples as required. The `RESULTS_DIR` refers to the folder specified with the CovPipe2 `--output` parameter.
