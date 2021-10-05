# The initial bison genome annotation is poor, polish with nanopolish

```
/work/gif/remkv6/Olsen/Bison/28_NanopolishPolishing
ln -s ../13_Polish/AllNanoporeReads.fastq
ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta


sh runBlobtoolsPrep.sh  BisonbisonGenome.fasta AllNanoporeReads.fastq

```

runBlobtoolsPrep.sh
```
#!/bin/bash


#sh runBlobtoolsPrep.sh Genome.fa Reads.fastq.gz
Genome=$1
Reads=$2
outname="${Reads%.*}_${Genome%.*}_minimap2.bam"
module load minimap2
minimap2 -x map-ont -k15 -a -t 36 $Genome $Reads > ${outname}
mkdir ${Reads%.*}dir; ml samtools
samtools sort -o ${outname%.*}_sorted.bam -T ${Reads%.*}dir --threads 24 ${outname}
samtools index  ${outname%.*}_sorted.bam
```
