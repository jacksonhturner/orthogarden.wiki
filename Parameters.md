# Parameters

When calling Orthogarden, in addition to the <link to calling from CLI> `nextflow run` command, you'll want to understand the necessary pipeline parameters. Note that all user parameters listed here must begin with `--` (dash dash).

## Necessary Parameters

|parameter|type|description|
|:-|:-|:-|
|`--publish-dir`|path|The directory for where work and output files are stored. More details are available on [Orthogarden's 'Accessing & Interpreting Output` wiki page](https://github.com/jacksonhturner/orthogarden/wiki/Accessing-and-Interpreting-Output).|
|`--input`|path|This must reference a comma-separated metadata file with the structure provided above.|
|`--augustus-ref`|string|This must be the name of the augustus reference used to annotate assemblies generated through the pipeline. Available references are available [through the augustus webpage.](https://bioinf.uni-greifswald.de/augustus/).|
|`--masking-threshold`|float|This is the proportion of missing data required for masking (0-1).|
|`--retain-third_pos`|bool|Include third codon positions in your phylogeny. This parameter must be declared as either true or false.|

Example:
```
nextflow run ~/orthogarden/main.nf \
    --publish-dir <> \
    --input metadata.csv \
    --augustus-ref <> \
    --masking-threshold <int> \
    --retain-third_pos false
```

## Optional Parameters
|parameter|type|description|default|
|:-|:-|:-|:-|
|`--kraken-db`|path|This must reference a kraken2 database, which must be downloaded onto the user's system if non-target contamination is to be filtered by Orthogarden.|false|
|`--skip_qc`|bool|Including this parameter will skip the FastQC and MultiQC steps of this pipeline. This parameter must be declared as either true or false.|true|
|`--skip-kraken`|bool|Including this parameter will skip the kraken2 step of this pipeline. This parameter must be declared as either true or false.|true|
|`--r1_adapter`|string|The R1 adapter sequence. If `--skip_qc` is declared, this parameter should be omitted.|false|
|`--r2_adapter`|string|The R2 adapter sequence. If `--skip_qc` is declared, this parameter should be omitted.|false|
|`--minimum-length`|int|Discard reads of this length in bp or less. If `--skip_qc` is declared, this parameter should be omitted.|30|
|`--buffer-n`|int|For processes that need to call containers on thousands of files, use n batches per container instead|500|
