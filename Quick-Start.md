This page describes how to run Orthogarden on a small example dataset composed of bacterial assemblies.

## Running Orthogarden with a test dataset

A directory provided in `orthogarden/example_runs/bacteria_four` contains the files to run Orthogarden on an example dataset containing assemblies constructed from 10 Rickettsiaceae bacteria. Assemblies of selected bacteria are available at `orthogarden/example_runs/bacteria_four/seqs/` and file paths for each are included within `orthogarden/example_runs/bacteria_four/metadata.csv`. Nextflow and Singularity must first be called prior to initiating Orthogarden. Orthogarden may then be initiated through executing the `orthogarden/example_runs/bacteria_four/run_bacteria_four.sh` shell script with `sh orthogarden/example_runs/bacteria_four/run_bacteria_four.sh`. 

If no errors occur, the pipeline will run from initiation to completion with no user input necessary. It is recommended for Orthogarden to be initiated in screen to ensure the pipeline runs without interruption. An image of the screen provided by Nextflow can be found below and is generated each time it is run. The following interface is provided by nextflow after a successful initiation and updates with the Orthogarden's progress in real time.

An image of the orthogarden interface goes here.

## Running Orthogarden on your data

It is possible to run orthogarden on your own dataset through manipulating an existing shell script and creating a custom metadata file. To configure these files, refer to [the 'Configuration' Orthogarden wiki page](https://github.com/jacksonhturner/orthogarden/wiki/Configuration).

