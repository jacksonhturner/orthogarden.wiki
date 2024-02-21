# Parameters

When calling Orthogarden, in addition to the <link to calling from CLI> `nextflow run` command, you'll want to understand the necessary pipeline parameters. Note that all user parameters listed here must begin with `--` (dash dash).

## Necessary Parameters

|parameter|type|description|
|:-|:-|:-|
|`--publish-dir`|path|Where work and output files are stored. See [Accessing & Interpreting Output](https://github.com/jacksonhturner/orthogarden/wiki/Accessing-and-Interpreting-Output).|
|`--input`|path|This must reference a comma-separated metadata file with the structure provided <here>.|
|`--augustus-ref`|string|Augustus reference identifier to annotate assemblies. Species list [here](https://github.com/Gaius-Augustus/Augustus/blob/master/docs/RUNNING-AUGUSTUS.md) and at [the augustus webpage.](https://bioinf.uni-greifswald.de/augustus/).|


Example (assuming results directory is where you want output and orthogarden is cloned to your $HOME directory):
```
nextflow run ~/orthogarden/main.nf \
    --publish-dir results \
    --input metadata.csv \
    --augustus-ref "aedes"
```

## Optional Parameters
|parameter|type|description|default|
|:-|:-|:-|:-|
|`--kraken-db`|path|Kraken2 database of non-target sequences to filter such as [these](https://benlangmead.github.io/aws-indexes/k2).|false|
|`--skip_qc`|bool|Skip the FastQC and MultiQC steps of this pipeline.|true|
|`--skip-kraken`|bool|Skip the kraken2 step of this pipeline.|true|
|`--skip_trim`|bool|Skip trimming steps|true|
|`--r1_adapter`|string|The R1 adapter sequence. Requires `--skip_trim` true.|false|
|`--r2_adapter`|string|The R2 adapter sequence. Requires `--skip_trim` true.|false|
|`--minimum-length`|int|Discard reads of this length in bp or less. Requires `--skip_trim` true.|30|
|`--buffer-n`|int|For processes that need to call containers on thousands of files, use n batches per container instead|500|
|`--threshold_val`|float|The threshold of OrthoFinder genes existing as SCG (0 to 1)|0.9|
|`--masking-threshold`|float|This is the proportion of missing data required for masking (0 to 1).|0.4|
|`--retain-third_pos`|bool|Include third codon positions in your phylogeny.|true|
