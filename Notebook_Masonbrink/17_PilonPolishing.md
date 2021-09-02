# Start polishing the Bison genome
```
/work/gif/remkv6/Olsen/Bison/13_Polish

ln -s ../07_ContigPurge/Ready2PolishBisonBison.fasta
ln -s /work/gif/archiveNova/Olsen/bison/AllNanoporeReads.fastq


sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.fasta

#runPilon.sh
###############################################################################
#!/bin/bash

#You must provide the following. Note variable DBDIR does not need a "/" at the end.
# sh runPilon.sh LongReads.fastq /work/GIF/remkv6/files genome.fa ShortReadsR1.fq ShortReadsR2.fq


PBReadsFq="$1"
DIR="$2"
GENOME="$3"
R1_FQ="$4"
R2_FQ="$5"

#module load hisat2
#hisat2-build ${GENOME} ${GENOME%.*}
#hisat2 -p 16 -x ${GENOME%.*} -1 $R1_FQ -2 $R2_FQ -S ${R1_FQ%.*}.sam
#module load samtools
#samtools view --threads 16 -b -o ${GENOME%.*}.${R1_FQ%.*}.bam ${GENOME%.*}.${R1_FQ%.*}.sam
#samtools sort -m 7G -o ${GENOME%.*}.${R1_FQ%.*}_sorted.bam -T Round3PilonPB_temp --threads 16 ${GENOME%.*}.${R1_FQ%.*}.bam
#samtools index ${GENOME%.*}.${R1_FQ%.*}_sorted.bam


module load minimap2
minimap2 -L -ax map-ont  ${GENOME} ${PBReadsFq}  >${GENOME%.*}.${PBReadsFq%.*}.sam

module load samtools
samtools view --threads 36 -b -o ${GENOME%.*}.${PBReadsFq%.*}.bam ${GENOME%.*}.${PBReadsFq%.*}.sam
samtools sort -m 2G -o ${GENOME%.*}.${PBReadsFq%.*}_sorted.bam -T Round3PilonPB_temp  ${GENOME%.*}.${PBReadsFq%.*}.bam
samtools index ${GENOME%.*}.${PBReadsFq%.*}_sorted.bam

module load pilon/1.22-s7zrot6
/opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon --genome ${GENOME} --unpaired ${GENOME%.*}.${PBReadsFq%.*}_sorted.bam --output ${GENOME%.*}.Pilon --outdir ${DIR} --changes --fix local,gaps --threads 36 --mingap 0 --chunksize 300000


```

### After the bam alignment I split the fasta and ran pilon separately for each chromosome

```
/work/gif/remkv6/Olsen/Bison/13_Polish
perl ~/common_scripts/fasta-splitter.pl --n-parts 34 Ready2PolishBisonBison.fasta

sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-01.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-02.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-03.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-04.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-05.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-06.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-07.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-08.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-09.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-10.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-11.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-12.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-13.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-14.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-15.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-16.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-17.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-18.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-19.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-20.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-21.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-22.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-23.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-24.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-25.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-26.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-27.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-28.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-29.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-30.fasta
sh runPilon.sh AllNanoporeReads.fastq /work/gif/remkv6/Olsen/Bison/13_Polish Ready2PolishBisonBison.part-31.fasta

```
### restart unfinished jobs
```
# jobs were timing out or running otu of memory, restarted with 30kb sectioning and 168hrs
grep -f <(ls -1 *Pilon.fasta |sed 's/\./\t/2' |awk '{print $1}' ) *sub |awk '{print $1}' |sed 's/:sh//g' |grep -v -f - <(ls -1 *sub) |grep -v "Long" |while read line; do echo "sed -i 's/48:00:00/168:00:00/g' "$line;done |less


java -Xmx120g -Djava.io.tmpdir=/work/gif/remkv6/Olsen/Bison/13_Polish/${GENOME} -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar  --genome ${GENOME} --unpaired Ready2PolishBisonBison.AllNanoporeReads_sorted.bam --output ${GENOME%.*}.Pilon --outdir ${DIR} --changes --fix local,gaps --threads 18 --mingap 0 --chunksize 30000

grep -f <(ls -1 *Pilon.fasta |sed 's/\./\t/2' |awk '{print $1}' ) *sub |awk '{print $1}' |sed 's/:sh//g' |grep -v -f - <(ls -1 *sub) |grep -v "Long" |while read line; do sbatch $line;done

# After much tweaking and running stuff on the head node, I am left with four jobs. Three fail on a memory usage issue, the last fails some error that may be due to an odd alignment.  Im pretty sure that the odd error is associated with the small scaffolds.  
Exception in thread "main" java.lang.reflect.InvocationTargetException
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at com.simontuffs.onejar.Boot.run(Boot.java:340)
        at com.simontuffs.onejar.Boot.main(Boot.java:166)
Caused by: java.lang.ArrayIndexOutOfBoundsException: -3
        at org.broadinstitute.pilon.PileUpRegion$$anonfun$addRead$1.apply(PileUpRegion.scala:161)
        at org.broadinstitute.pilon.PileUpRegion$$anonfun$addRead$1.apply(PileUpRegion.scala:127)
        at scala.collection.Iterator$class.foreach(Iterator.scala:893)
        at scala.collection.AbstractIterator.foreach(Iterator.scala:1336)
        at scala.collection.IterableLike$class.foreach(IterableLike.scala:72)
        at scala.collection.AbstractIterable.foreach(Iterable.scala:54)
        at org.broadinstitute.pilon.PileUpRegion.addRead(PileUpRegion.scala:127)
        at org.broadinstitute.pilon.BamFile$$anonfun$process$1.apply(BamFile.scala:121)
        at org.broadinstitute.pilon.BamFile$$anonfun$process$1.apply(BamFile.scala:114)
        at scala.collection.Iterator$class.foreach(Iterator.scala:893)
        at scala.collection.AbstractIterator.foreach(Iterator.scala:1336)
        at org.broadinstitute.pilon.BamFile.process(BamFile.scala:114)
        at org.broadinstitute.pilon.GenomeRegion.processBam(GenomeRegion.scala:279)
        at org.broadinstitute.pilon.GenomeFile$$anonfun$processRegions$4$$anonfun$apply$3.apply(GenomeFile.scala:111)
        at org.broadinstitute.pilon.GenomeFile$$anonfun$processRegions$4$$anonfun$apply$3.apply(GenomeFile.scala:111)
        at scala.collection.immutable.List.foreach(List.scala:381)
        at org.broadinstitute.pilon.GenomeFile$$anonfun$processRegions$4.apply(GenomeFile.scala:111)
        at org.broadinstitute.pilon.GenomeFile$$anonfun$processRegions$4.apply(GenomeFile.scala:108)
        at scala.collection.Iterator$class.foreach(Iterator.scala:893)
        at scala.collection.AbstractIterator.foreach(Iterator.scala:1336)
        at scala.collection.parallel.ParIterableLike$Foreach.leaf(ParIterableLike.scala:972)
        at scala.collection.parallel.Task$$anonfun$tryLeaf$1.apply$mcV$sp(Tasks.scala:49)
        at scala.collection.parallel.Task$$anonfun$tryLeaf$1.apply(Tasks.scala:48)
        at scala.collection.parallel.Task$$anonfun$tryLeaf$1.apply(Tasks.scala:48)
        at scala.collection.parallel.Task$class.tryLeaf(Tasks.scala:51)
        at scala.collection.parallel.ParIterableLike$Foreach.tryLeaf(ParIterableLike.scala:969)
        at scala.collection.parallel.AdaptiveWorkStealingTasks$WrappedTask$class.internal(Tasks.scala:169)
        at scala.collection.parallel.AdaptiveWorkStealingForkJoinTasks$WrappedTask.internal(Tasks.scala:443)
        at scala.collection.parallel.AdaptiveWorkStealingTasks$WrappedTask$class.compute(Tasks.scala:149)
        at scala.collection.parallel.AdaptiveWorkStealingForkJoinTasks$WrappedTask.compute(Tasks.scala:443)
        at scala.concurrent.forkjoin.RecursiveAction.exec(RecursiveAction.java:160)
        at scala.concurrent.forkjoin.ForkJoinTask.doExec(ForkJoinTask.java:260)
        at scala.concurrent.forkjoin.ForkJoinPool$WorkQueue.runTask(ForkJoinPool.java:1339)
        at scala.concurrent.forkjoin.ForkJoinPool.runWorker(ForkJoinPool.java:1979)
        at scala.concurrent.forkjoin.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:107)

```


###  Reduce bam coverage and rerun pilon on remaining contigs/scaffolds
```
# as time is priority I've decided to do a hard cut on the number of reads used for polishing on these chromosomes.  reducing to 30% of previous size.

#moving to new folder to clarify what is happening
/work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES
#get all the unfinished contigs
cat ../Ready2PolishBisonBison.part-01.fasta ../Ready2PolishBisonBison.part-21.fasta ../Ready2PolishBisonBison.part-28.fasta ../Ready2PolishBisonBison.part-30.fasta >RemainingContigs.fasta
#split into smallest parts
~/common_scripts/fasta-splitter.pl --n-parts 100 RemainingContigs.fasta

#filter the bam file to cut coverage to 30%, to only these remaining contigs, and only within the boundaries in set in the bed file (nothing mapping off of the end, hopefully fixes the odd error)
ml bioawk; bioawk -c fastx '{print $name,"1",length($seq)}' RemainingContigs.fasta|tr " " "\t"  >FastaNames.bed

#subsample the reads -- ~30Gb bam to ~7Gb bam
ml samtools; samtools view -b -s 0.3 -L FastaNames.bed ../*bam >subsampledReads.bam
samtools index subsampledReads.bam

#hardcoded in the bam file to runPilon.  subsampl..  below is just a place holder for the script to run.
for f in *part*fasta; do echo "sh runPilon.sh subsampledReads.bam /work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES " $f;done >PilonFinish.sh

#little contigs ran without error.

```

### Reducing bam coverage is not enough to finish 2/4 remaining sccaffolds.  capping coverage
```
#this should fix reads mapping off of reference
picard CleanSam I=subsampledReads.bam O=subsampledReads.sam
samtools view -b -o subsampledReads.sam subsampledReads.bam
samtools index subsampledReads.bam
#this failed because there were reads mapping off of the end of the reference.  
echo "ml jdk; ml samtools;java -Djava.io.tmpdir=TEMP/ -Xmx120g -jar jvarkit/dist/sortsamrefname.jar --samoutputformat BAM ../Ready2PolishBisonBison.AllNanoporeReads_sorted.bam |java -jar jvarkit/dist/biostar154220.jar  --samoutputformat BAM -n 30 |samtools sort -o ../Ready2PolishBisonBison.AllNanoporeReadsreduced_sorted.bam - ">ReduceBams.sh

```

## still running into memory usage problems, so cutting bam file to just the chromosome being polished
```
/work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES
bioawk -c fastx '{print $name,1,length($seq)}' RemainingContigs.part-003.fasta |tr " " "\t" >RemainingContigs.part-003.bed
bioawk -c fastx '{print $name,1,length($seq)}' RemainingContigs.part-004.fasta |tr " " "\t" >RemainingContigs.part-004.bed
bioawk -c fastx '{print $name,1,length($seq)}' RemainingContigs.part-005.fasta |tr " " "\t" >RemainingContigs.part-005.bed

samtools view -b -L RemainingContigs.part-003.bed -o RemainingContigs.part-003.bam subsampledReads.bam
samtools view -b -L RemainingContigs.part-004.bed -o RemainingContigs.part-004.bam subsampledReads.bam
samtools view -b -L RemainingContigs.part-005.bed -o RemainingContigs.part-005.bam subsampledReads.bam

```

###  making pilon choose targets.  If it doesnt get polished, it stays unpolished
```
/work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES/01_Splitter
cat ../RemainingContigs.part-003.fasta ../RemainingContigs.part-004.fasta ../RemainingContigs.part-005.fasta>remainder.fasta
bioawk -c fastx '{print $name, length($seq)}' remainder.fasta >chrom.sizes
ln -s ../subsampledReads.bam
ln -s ../subsampledReads.bam.bai
bedtools makewindows -g chrom.sizes -w 1000000 |awk '{if($2==0) {print $1"\t1\t"$3} else {print $0}}' >Windows.bed
less Windows.bed |sed 's/\t/_/g' |while read line; do mkdir $line"_TEMP"; done
java -Xmx190g -Djava.io.tmpdir=PGA_scaffold20__53_contigs__length_159089406_1_1000000_TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome remainder.fasta --unpaired subsampledReads.bam --output PGA_scaffold20__53_contigs__length_159089406_1_1000000.pilon.out --outdir /work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES/01_Splitter --changes --fix all --threads 36 --targets PGA_scaffold20__53_contigs__length_159089406:1-1000000 --chunksize 50000
```
