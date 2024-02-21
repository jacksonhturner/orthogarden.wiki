## Dependencies

Orthogarden is built for LINUX-based systems and relies on **Nextflow** and **Apptainer** (FKA Singularity). Both must be installed and available in your working environment prior to use.

Nextflow installation routes:
- [Nextflow quick install guide](https://www.nextflow.io/docs/latest/getstarted.html) (requires Java)
- [Nextflow conda image](https://anaconda.org/bioconda/nextflow) (requires Anaconda)

Apptainer installation routes:
- [Apptainer quick install](https://apptainer.org/docs/user/latest/quick_start.html#quick-installation)
- [Apptainer binary](https://apptainer.org/docs/admin/1.2/installation.html) See "Install unprivileged from pre-built binaries".
- we recommend against using the conda package for singularity (v3.8.7) as it is quite dated and has been found to have unintended behaviors with Orthogarden

Installation onto a server with robust CPU and memory is highly recommended. This software has been tested on multi-user server (RHEL 8.9; 503GB; 96 cores) and using slurm management settings on the University of Tennessee ISAAC-NG HPC.



## Installation

Orthogarden is publicly available through [its github page](https://github.com/jacksonhturner/orthogarden/).

```
git clone https://github.com/jacksonhturner/orthogarden.git
```

