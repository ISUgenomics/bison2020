# Start assembly of bison genome with nanopore data using Canu

#prestart on nova
```
#/work/gif/remkv6/Olsen/03_Flye
Version  Flye 2.6-release
cat  ../02_poreChop/Porechop/x*fastq >AllTrimmedNanopore.fastq

ml miniconda3; source activate flye;flye --resume --nano-raw AllTrimmedNanopore.fastq -g 3g -o /work/gif/remkv6/Olsen/03_Flye -t 30 --asm-coverage 30

Used node with 370Gb ram,  the job failes due to memory shortage
```


### Move data to condo, as nova does not have large enough queue time for huge node
```
#/work/GIF/remkv6/Olsen/Bison/01_Data

#copied from nova
AllTrimmedNanopore.fastq
```

### run Flye

```
#/work/GIF/remkv6/Olsen/Bison/03_Flye

ln -s ../01_Data/AllTrimmedNanopore.fastq


#!/bin/bash
#SBATCH -A its-hpc-condo-las-free
#SBATCH -N 1
#SBATCH -p freefat
#SBATCH --ntasks-per-node=16
#SBATCH -t 168:00:00
#SBATCH -J flye_0
#SBATCH -o flye_0.o%j
#SBATCH -e flye_0.e%j
#SBATCH --mail-user=remkv6@istate.edu
#SBATCH --mail-type=begin
#SBATCH --mail-type=end
cd $SLURM_SUBMIT_DIR
ulimit -s unlimited
module use /work/GIF/software/modules
ml miniconda3; source activate flye;flye  --nano-raw AllTrimmedNanopore.fastq -g 3g -o /work/GIF/remkv6/Olsen/Bison/03_Flye -t 16 --asm-coverage 30
scontrol show job $SLURM_JOB_ID

```
