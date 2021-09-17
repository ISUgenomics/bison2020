# Trinity

Run Trinity on RNA-Seq data that Rick has identified.


## Download singularity container

* Sep 9, 2021
* /work/gif/severin/Olsen/Bison2020/03_Trinity

```
wget https://data.broadinstitute.org/Trinity/TRINITY_SINGULARITY/trinityrnaseq.v2.13.2.simg
```

## Merge and sort bam files into a single file

```
#softlink the bam files
ls /work/gif/remkv6/Olsen/Bison/15_AlignRNAseq/*bam | xargs -I xx ln -s xx

module load samtools/1.10-py3-xuj7ylj
samtools merge --threads 15 -O BAM -1 - *.bam | samtools sort -m 5G --threads 15 - -o bison_merged_sorted.bam &
# remove the softlinks
rm SRR16590*bam
```

## SLURM trinity script

```
#!/bin/bash
#SBATCH -N 1
#SBATCH -p huge
#SBATCH --mem 3Tb
#SBATCH --ntasks-per-node=96 # For Trinity always reserve the whole node
#SBATCH -t 24:00:00
#SBATCH -J trinitybison
#SBATCH -o trinitybison.o%j
#SBATCH -e trinitybison.e%j
#SBATCH --mail-user=severin@iastate.edu
#SBATCH --mail-type=begin
#SBATCH --mail-type=end
cd $SLURM_SUBMIT_DIR
ulimit -s unlimited
scontrol show job $SLURM_JOB_ID

# load modules

module load singularity

cd ${TMPDIR}
RC=1
date
while [[ $RC -ne 0 ]]; do
rsync -rvts --exclude=log $SLURM_SUBMIT_DIR/ $TMPDIR/
RC=$?
sleep 10
done
date


# running Trinity after mounting our working directory inside the container using $PWD.


singularity exec --bind $PWD trinityrnaseq.v2.13.2.simg Trinity --genome_guided_bam bison_merged_sorted.bam \
         --genome_guided_max_intron 10000 \
         --max_memory 2800G --CPU 96


RC=1
date
while [[ $RC -ne 0 ]]; do
rsync -rts $TMPDIR/ $SLURM_SUBMIT_DIR/
RC=$?
sleep 10
done
date
scontrol show job $SLURM_JOB_ID
```


```
rsync -rvts --exclude=log /mnt/bgfs/severin/3322103/trinity_out_dir /work/gif/severin/Olsen/Bison2020/03_Trinity
```
