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

### Assemblathon Stats

```
assemblyStats assembly.fasta
Number of Scaffolds:                 4515
Total Nucleotide content             2800683696
Longest Scaffolds:                    101595902 89123036 71741953 67382352 64785861      >contig_229 >contig_236 >scaffold_1208 >contig_833 >contig_337
Shortest Scaffolds:                  248 336 395 456 472         >contig_2703 >contig_11131 >contig_4138 >contig_2192 >contig_10505
Mean Scaffold Size                   620306
Median Scaffold length               6028.0
N50 Scaffold length                  31677948
L50 Scaffold length                  29
N90 Scaffold length                  2833379
L90 Scaffold length                  138

                                      #Scaffs   % Scaffolds      Nucleotides     % Nucleotide Content
Number of Scaffolds [0-1K) nt         395        8.748 %         294679                  0.010 %
Number of Scaffolds [1K-10K) nt       2233       49.45 %         8377932         0.299 %
Number of Scaffolds [10K-100K) nt     1086       24.05 %         47951507        1.712 %
Number of Scaffolds [100K-1M) nt      624        13.82 %         154976802       5.533 %
Number of Scaffolds [1M-10M) nt       105        2.325 %         446189452       15.93 %
Number of Scaffolds > 10M nt          72         1.594 %         2142893324      76.51 %
```

Very well assembled here.  N50 at 31Mb suggesting nearly chromosomal.


Transferred this to nova

rsync -avz -e ssh severin@condodtn.its.iastate.edu:/work/GIF/remkv6/Olsen/Bison/03_Flye /work/gif/severin/Olsen/Bison2020



For Comparison this is the INITIAL Phase Genomics Assembly stats
```
/work/gif/remkv6/Olsen/Bison/04_Synteny

new_Assemblathon.pl PGA_assembly.fasta

---------------- Information for assembly 'PGA_assembly.fasta' ----------------


                                         Number of scaffolds       3126
                                     Total size of scaffolds 2800823796
                                            Longest scaffold  159089406
                                           Shortest scaffold        248
                                 Number of scaffolds > 1K nt       2804  89.7%
                                Number of scaffolds > 10K nt       1188  38.0%
                               Number of scaffolds > 100K nt        436  13.9%
                                 Number of scaffolds > 1M nt         31   1.0%
                                Number of scaffolds > 10M nt         30   1.0%
                                          Mean scaffold size     895977
                                        Median scaffold size       5161
                                         N50 scaffold length  102537418
                                          L50 scaffold count         12
                                         n90 scaffold length   51725159
                                          L90 scaffold count         27
```
This is the Assembly after we found that the Y chromosome and X chromosome were merged. 
```
---------------- Information for assembly '/work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta' ----------------


                                         Number of scaffolds       2941
                                     Total size of scaffolds 2800842496
                                            Longest scaffold  159089406
                                           Shortest scaffold        248
                                 Number of scaffolds > 1K nt       2634  89.6%
                                Number of scaffolds > 10K nt       1106  37.6%
                               Number of scaffolds > 100K nt        409  13.9%
                                 Number of scaffolds > 1M nt         31   1.1%
                                Number of scaffolds > 10M nt         31   1.1%
                                          Mean scaffold size     952344
                                        Median scaffold size       5028
                                         N50 scaffold length  102899635
                                          L50 scaffold count         12
                                         n90 scaffold length   49197014
                                          L90 scaffold count         28

```