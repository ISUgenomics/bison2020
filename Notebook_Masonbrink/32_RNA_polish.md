# Cap coverage of RNA-seq for polishing the genome genic regions

```
/work/gif/remkv6/Olsen/Bison/30_PolishAllRNA

ln -s  ../29_PolishRNA/BisonbisonGenome.fasta
ln -s  ../29_PolishRNA/bison_merged_sorted.bam
ln -s ../29_PolishRNA/bison_merged_sorted.bam.bai

sh runBamCoverageCap.sh bison_merged_sorted.bam
```

runBamCoverageCap.sh
```
#!/bin/bash
BAM=$1
mkdir TEMP

ml jdk
ml samtools

ln -s /work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES/jvarkit/
java -Djava.io.tmpdir=TEMP/ -Xmx120g -jar jvarkit/dist/sortsamrefname.jar --samoutputformat BAM $BAM |java -jar jvarkit/dist/biostar154220.jar  --samoutputformat BAM -n 100 |samtools sort -o ${BAM%.*}reduced.bam -
samtools index ${BAM%.*}reduced.bam

```
