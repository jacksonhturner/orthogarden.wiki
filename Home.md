Welcome to the Orthogarden wiki!

## What makes Orthogarden unique

* Automated/minimal user input
* Scalable
* Configurable
* No reference genes required 
* Uses any combination of paired-end reads and assemblies

## Use cases

* Make phylogenies with well-characterized taxa
* Make phylogenies with poorly-characterized taxa
* Anything where a ML phylogeny would be useful

## Input/output files

To use orthogarden, you'll need to provide a comma-separated (csv) metadata file that contains *either* paired-end sequences or assembled reference genomes.

The formatting must match the following, including header:
```
id,r1,r2,ref
taxonA,/path/to/forward.fastq,/path/to/reverse.fastq,
taxonB,/path/to/forward.fastq/path/to/reverse.fastq,
taxonC,,,reference.fna
```

<notes on using the included helper script>

## Scalability

## Example phylogenies (mostly for later)

## And more!
