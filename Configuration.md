Orthogarden requires two inputs to run, a metadata file organized as a .csv file and a configurable shell script.


## Metadata .csv file

The metadata file contains four columns with a header of `id,r1,r2,ref`. The header must be present in the file for Orthogarden to function. Samples must either be short, paired-end reads or an assembly. There are no plans for Orthogarden to support single-end reads. The descriptions for the four columns are as follows:

`id` A personal identifier for a particular sample

`r1` The file path to the forward set of short reads for a particular sample. If this sample is an assembly, leave this column blank.

`r2` The file path to the reverse set of short reads for a particular sample. If this sample is an assembly, leave this column blank.

`ref` The file path to the assembly of a particular sample. If this sample is a set of short reads, leave this column blank.

## Shell script

A shell script featuring parameters, both necessary and optional, is required to initiate Orthogarden. A description of parameters is provided below:

### Necessary Parameters

`nextflow run ../orthogarden/main.nf` While technically not a parameter itself, this must be the first line of the shell script, as it initiates the Nextflow pipeline.

`--publish-dir` The directory for where work and output files are stored. More details are available on [Orthogarden's 'Accessing & Interpreting Output` wiki page](https://github.com/jacksonhturner/orthogarden/wiki/Accessing-and-Interpreting-Output).

`--input` This must reference a comma-separated metadata file with the structure provided above. 

`--augustus-ref` This must be the name of the augustus reference used to annotate assemblies generated through the pipeline. Available references are available [through the augustus webpage.](https://bioinf.uni-greifswald.de/augustus/).

`--masking-threshold` This is the proportion of missing data required for masking (0-1).

`--retain-third_pos` Include third codon positions in your phylogeny. This parameter must be declared as either true or false.

### Optional Parameters

`--kraken-db` This must reference a kraken2 database, which must be downloaded onto the user's system if non-target contamination is to be filtered by Orthogarden.

`--skip_qc` Including this parameter will skip the FastQC and MultiQC steps of this pipeline. This parameter must be declared as either true or false. 

`--skip-kraken` Including this parameter will skip the kraken2 step of this pipeline. This parameter must be declared as either true or false. 

`--r1_adapter` The R1 adapter sequence. If `--skip_qc` is declared, this parameter should be omitted.

`--r2_adapter` The R2 adapter sequence. If `--skip_qc` is declared, this parameter should be omitted.

`--minimum-length` Discard reads of this length in bp or less. If `--skip_qc` is declared, this parameter should be omitted.

`--buffer-n` 
