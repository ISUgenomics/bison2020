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
These scripts could only finish the contigs and would error out on the chromosomes
```
Exception in thread "main" java.lang.reflect.InvocationTargetException
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at com.simontuffs.onejar.Boot.run(Boot.java:340)
        at com.simontuffs.onejar.Boot.main(Boot.java:166)
Caused by: java.lang.ArrayIndexOutOfBoundsException
```

### Start targeted pilon
```
ml bioawk; bioawk -c fastx '{print $name, length($seq)}' BisonbisonGenome.fasta >chrom.sizes

ml bedtools2;bedtools makewindows -g chrom.sizes -w 3000000 |awk '{if($2==0) {print $1"\t1\t"$3} else {print $0}}' >Windows.bed
less Windows.bed |sed 's/\t/_/g' |while read line; do mkdir $line"_TEMP"; done

less Windows.bed |sed 's/\t/_/1' |sed 's/\t/_/1' |while read line; do echo "ml pilon ; java -Xmx190g -Djava.io.tmpdir="$line"_TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome BisonbisonGenome.fasta --frags NoSplices.bam --output "$line".pilon.out --outdir /work/gif/remkv6/Olsen/Bison/30_PolishAllRNA --changes --fix bases --threads 36 --targets "$line" --chunksize 50000";done |sed 's/_/:/11' |sed 's/_/-/11' >TargetedPilon.sh
```
