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
### run Pilon
```
module load pilon
java -Xmx120g -Djava.io.tmpdir=TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome BisonbisonGenome.fasta --paired Reducedbison_merged_sorted.bam --output BisonbisonGenome.Pilon.fasta --outdir /work/gif/remkv6/Olsen/Bison/30_PolishAllRNA --changes --fix bases --threads 18 --mingap 0 --chunksize 100000
```
Could not finish due to time out

Split genome and restart pilon for each chromosome per node
```
 perl ~/common_scripts/fasta-splitter.pl --n-parts 34 BisonbisonGenome.Pilon.fasta

 for f in *part*; do mkdir ${f}TEMP ;echo "java -Xmx120g -Djava.io.tmpdir="${f}"TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome "$f"  --frags bison_merged_sortedreduced.bam --output "${f%.*}".out --outdir /work/gif/remkv6/Olsen/Bison/30_PolishAllRNA --changes --fix bases --threads 36 --mingap 0 --chunksize 1000" ;done >HICPilon.sh
 

```
