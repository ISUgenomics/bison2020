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

<<<<<<< HEAD

### Results

```
---------------- Information for assembly 'assembly.fasta' ----------------


                                         Number of scaffolds       4515
                                     Total size of scaffolds 2800683696
                                            Longest scaffold  101595902
                                           Shortest scaffold        248
                                 Number of scaffolds > 1K nt       4119  91.2%
                                Number of scaffolds > 10K nt       1887  41.8%
                               Number of scaffolds > 100K nt        801  17.7%
                                 Number of scaffolds > 1M nt        177   3.9%
                                Number of scaffolds > 10M nt         72   1.6%
                                          Mean scaffold size     620306
                                        Median scaffold size       6028
                                         N50 scaffold length   31677948
                                          L50 scaffold count         29
                                         n90 scaffold length    2833379
                                          L90 scaffold count        138
                                                 scaffold %A      28.72
                                                 scaffold %C      21.26
                                                 scaffold %G      21.29
                                                 scaffold %T      28.72
                                                 scaffold %N       0.00
                                         scaffold %non-ACGTN       0.00
                             Number of scaffold non-ACGTN nt          0

                Percentage of assembly in scaffolded contigs      18.6%
              Percentage of assembly in unscaffolded contigs      81.4%
                      Average number of contigs per scaffold        1.0
Average length of break (>25 Ns) between contigs in scaffold        100

                                           Number of contigs       4657
                              Number of contigs in scaffolds        263
                          Number of contigs not in scaffolds       4394
                                       Total size of contigs 2800669496
                                              Longest contig  101595902
                                             Shortest contig        248
                                   Number of contigs > 1K nt       4261  91.5%
                                  Number of contigs > 10K nt       2015  43.3%
                                 Number of contigs > 100K nt        845  18.1%
                                   Number of contigs > 1M nt        189   4.1%
                                  Number of contigs > 10M nt         72   1.5%
                                            Mean contig size     601389
                                          Median contig size       6499
                                           N50 contig length   27937641
                                            L50 contig count         31
                                           n90 contig length    2482736
                                            L90 contig count        151
                                                   contig %A      28.72
                                                   contig %C      21.26
                                                   contig %G      21.29
                                                   contig %T      28.72
                                                   contig %N       0.00
                                           contig %non-ACGTN       0.00
                               Number of contig non-ACGTN nt          0


```

Mostly chromosome arms.
=======
### Assemblathon Stats
```
Number of scaffolds       4515
                                    Total size of scaffolds 2800683696
                                           Longest scaffold  101595902
                                          Shortest scaffold        248
                                Number of scaffolds > 1K nt       4119  91.2%
                               Number of scaffolds > 10K nt       1887  41.8%
                              Number of scaffolds > 100K nt        801  17.7%
                                Number of scaffolds > 1M nt        177   3.9%
                               Number of scaffolds > 10M nt         72   1.6%
                                         Mean scaffold size     620306
                                       Median scaffold size       6028
                                        N50 scaffold length   31677948
                                         L50 scaffold count         29
                                                scaffold %A      28.72
                                                scaffold %C      21.26
                                                scaffold %G      21.29
                                                scaffold %T      28.72
                                                scaffold %N       0.00
                                        scaffold %non-ACGTN       0.00
                            Number of scaffold non-ACGTN nt          0
```

Very well assembled here.  N50 at 31Mb suggesting nearly chromosomal.
>>>>>>> 2f204d235b196955fa18e89eaa4359d7fabf1345
