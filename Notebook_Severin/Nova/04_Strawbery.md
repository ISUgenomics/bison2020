# Strawberry transcriptome assembly

* Sep 17, 2021
* /work/gif/severin/Olsen/Bison2020/04_Strawberry

## Download singularity image

```
singularity pull docker://ruolinliu/strawberry:v1.1.1
```

## Softlink the merged bam file

This file was merged for the trinity assembly and was aligned to the genome using STAR

```
ln -s /work/gif/severin/Olsen/Bison2020/03_Trinity/bison_merged_sorted.bam
```

## Run Strawberry

```
singularity exec --bind $PWD strawberry_v1.1.1.sif /home/strawberry/bin/strawberry -p 96 -o bison_strawberry.gtf bison_merged_sorted.bam 2> strawberry.log &
```
