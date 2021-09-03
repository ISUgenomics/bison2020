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
This was successful.  Only 6Mb did not get polished.  4/6 on the end of one chromosome.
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

### Concatenating polished chromosome parts with unpolished parts




Find and grab the regions that were not polished
```
ls *changes |sed 's/\pilon.out.changes//g' |grep -v -f -  PilonTargeting.sh |awk '{print $11}' |sed 's/_/:/8' |sed 's/_/-/8' |sed 's/\.pilon\.out//g' |while read line; do samtools faidx remainder.fasta $line |sed 's/:/_/g' |sed 's/-/_/g' >$line.pilon.out.fasta;done

# samtools wants the headers with : and - spacing for chr and location, but I need them to be in the same format as the others
ls -1 *\:* |awk '{print $1,$1}' |sed 's/\:/_/2' |sed 's/-/_/2' |sed 's/^/mv /g' >fixname.sh
```
PGA_scaffold20
```

ls -1 *fold20*fasta |sed 's/__/_/g' |sort -t _ -k7,7V |sed 's/_/__/4' |sed 's/_/__/2' |tr "\n" " " |sed 's/^/cat /g' |sed 's/$/> PGA_SCAFFOLD20.fasta/g' >concatenate20.sh
sh concatenate20.sh


#do I have them all? yes
grep -c "fold20" PilonTargeting.sh
160
ls -1 *fold20*fasta |sed 's/__/_/g' |sort -t _ -k2,2V -k7,7n |wc -l
160

# Get rid of the separate fasta headers created during targeting.
grep -v ">" PGA_SCAFFOLD20.fasta |tr "\n" " " |sed 's/ //g'|cat <(echo ">PGA_scaffold20__53_contigs__length_159089406_pilon") -  |fold -w 60 >FinishedPGA_SCAFFOLD20.fasta
```

PGA_scaffold27
```
ls -1 *fold27*fasta |sed 's/__/_/g' |sort -t _ -k7,7V |sed 's/_/__/4' |sed 's/_/__/2' |tr "\n" " " |sed 's/^/cat /g' |sed 's/$/> PGA_SCAFFOLD27.fasta/g' >concatenate27.sh
sh concatenate27.sh

#do I have them all? yes
grep -c "fold27" PilonTargeting.sh
127
ls -1 *fold27*fasta |sed 's/__/_/g' |sort -t _ -k2,2V -k7,7n |wc -l
127

# Get rid of the separate fasta headers created during targeting.
grep -v ">" PGA_SCAFFOLD27.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g'|cat <(echo ">PGA_scaffold27__177_contigs__length_126530276_pilon") - |fold -w 60 >FinishedPGA_SCAFFOLD27.fasta

```

PGA_scaffold29
```
PGA_scaffold29__116_contigs__length_84754732_69000000_70000000.pilon.out.fasta

ls -1 *fold29*fasta |sed 's/__/_/g' |sort -t _ -k7,7V |sed 's/_/__/4' |sed 's/_/__/2' |tr "\n" " " |sed 's/^/cat /g' |sed 's/$/> PGA_SCAFFOLD29.fasta/g' >concatenate29.sh
sh concatenate27.sh

#do I have them all? yes
grep -c "fold29" PilonTargeting.sh
85
ls -1 *fold29*fasta |sed 's/__/_/g' |sort -t _ -k2,2V -k7,7n |wc -l
85

# Get rid of the separate fasta headers created during targeting.
grep -v ">" PGA_SCAFFOLD29.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g'|cat <(echo ">PGA_scaffold29__116_contigs__length_84754732_pilon") - |fold -w 60 >FinishedPGA_SCAFFOLD29.fasta
```

# Concatenate fastas, sort, and rename
```
/work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES/01_Splitter
cat <(awk '{print $0}' FinishedPGA_SCAFFOLD29.fasta) <(awk '{print $0}' FinishedPGA_SCAFFOLD27.fasta) <(awk '{print $0}' FinishedPGA_SCAFFOLD20.fasta) ../RemainingContigs.part-002.Pilon.fasta ../RemainingContigs.part-001.Pilon.fasta ../../*Pilon.fasta |tr " " "\n" >PolishedUnsortedGenome.fasta

Sort fastas by size
bioawk -c fastx '{print $name,length($seq)}' PolishedUnsortedGenome.fasta |sort -k2,2nr |awk '{print $1}' |while read line; do cdbyank PolishedUnsortedGenome.fasta.cidx $line >>SortedPolishedGenome.fasta;done

#rename fasta sequences appropriately -- no mitochondria included.
sed -i 's/PGA_scaffold20__53_contigs__length_159089406_pilon/Chromosome_01/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold0__21_contigs__length_136981730_pilon/Chromosome_02/g' ReallySortedPolishedGenome.fasta       
sed -i 's/PGA_scaffold27__177_contigs__length_126530276_pilon/Chromosome_03/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold19__89_contigs__length_120514514_pilon/Chromosome_04/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold18__125_contigs__length_120443455_pilon/Chromosome_X/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold9__23_contigs__length_119907400_pilon/Chromosome_05/g' ReallySortedPolishedGenome.fasta       
sed -i 's/PGA_scaffold12__45_contigs__length_118688902_pilon/Chromosome_06/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold11__26_contigs__length_113705405_pilon/Chromosome_07/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold10__33_contigs__length_111316166_pilon/Chromosome_08/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold2__11_contigs__length_106646139_pilon/Chromosome_09/g' ReallySortedPolishedGenome.fasta       
sed -i 's/PGA_scaffold24__58_contigs__length_106264627_pilon/Chromosome_10/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold14__34_contigs__length_102899635_pilon/Chromosome_11/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold8__32_contigs__length_89699444_pilon/Chromosome_12/g' ReallySortedPolishedGenome.fasta        
sed -i 's/PGA_scaffold29__116_contigs__length_84754732_pilon/Chromosome_13/g' ReallySortedPolishedGenome.fasta      
sed -i 's/PGA_scaffold26__54_contigs__length_84472810_pilon/Chromosome_14/g' ReallySortedPolishedGenome.fasta       
sed -i 's/PGA_scaffold1__39_contigs__length_84299378_pilon/Chromosome_15/g' ReallySortedPolishedGenome.fasta        
sed -i 's/PGA_scaffold21__13_contigs__length_80962586_pilon/Chromosome_16/g' ReallySortedPolishedGenome.fasta       
sed -i 's/PGA_scaffold4__4_contigs__length_72986765_pilon/Chromosome_17/g' ReallySortedPolishedGenome.fasta
sed -i 's/PGA_scaffold7__2_contigs__length_71745242_pilon/Chromosome_18/g' ReallySortedPolishedGenome.fasta
sed -i 's/PGA_scaffold25__165_contigs__length_71616974_pilon/Chromosome_19/g' ReallySortedPolishedGenome.fasta   
sed -i 's/PGA_scaffold6__13_contigs__length_68497682_pilon/Chromosome_20/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold23__54_contigs__length_65758907_pilon/Chromosome_21/g' ReallySortedPolishedGenome.fasta    
sed -i 's/PGA_scaffold13__2_contigs__length_62508242_pilon/Chromosome_22/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold3__28_contigs__length_61544912_pilon/Chromosome_23/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold28__153_contigs__length_60942076_pilon/Chromosome_24/g' ReallySortedPolishedGenome.fasta   
sed -i 's/PGA_scaffold30__98_contigs__length_53334967_pilon/Chromosome_25/g' ReallySortedPolishedGenome.fasta    
sed -i 's/PGA_scaffold5__16_contigs__length_52017738_pilon/Chromosome_26/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold16__41_contigs__length_49197014_pilon/Chromosome_27/g' ReallySortedPolishedGenome.fasta    
sed -i 's/PGA_scaffold15__2_contigs__length_45968509_pilon/Chromosome_28/g' ReallySortedPolishedGenome.fasta     
sed -i 's/PGA_scaffold22__13_contigs__length_42586169_pilon/Chromosome_29/g' ReallySortedPolishedGenome.fasta    
sed -i 's/PGA_scaffold17__79_contigs__length_31058771_pilon/Chromosome_Y/g' ReallySortedPolishedGenome.fasta    
sed -i 's/contig_9118__unscaffolded_pilon/Contig_01/g' ReallySortedPolishedGenome.fasta
sed -i 's/contig_8137__unscaffolded_pilon/Contig_02/g' ReallySortedPolishedGenome.fasta
sed -i 's/contig_4527__unscaffolded_pilon/Contig_03/g' ReallySortedPolishedGenome.fasta
sed -i 's/contig_8733__unscaffolded_pilon/Contig_04/g' ReallySortedPolishedGenome.fasta
sed -i 's/contig_7110__unscaffolded_pilon/Contig_05/g' ReallySortedPolishedGenome.fasta
sed -i 's/contig_3257__unscaffolded_pilon/Contig_06/g' ReallySortedPolishedGenome.fasta
sed -i 's/contig_4328__unscaffolded_pilon/Contig_07/g' ReallySortedPolishedGenome.fasta

#This is all of the sed commaonds above combined into one
sed  -e 's/PGA_scaffold20__53_contigs__length_159089406_pilon/Chromosome_01/g' ReallySortedPolishedGenome.fasta -e  's/PGA_scaffold0__21_contigs__length_136981730_pilon/Chromosome_02/g' -e         's/PGA_scaffold27__177_contigs__length_126530276_pilon/Chromosome_03/g' -e       's/PGA_scaffold19__89_contigs__length_120514514_pilon/Chromosome_04/g' -e        's/PGA_scaffold18__125_contigs__length_120443455_pilon/Chromosome_X/g' -e       's/PGA_scaffold9__23_contigs__length_119907400_pilon/Chromosome_05/g' -e         's/PGA_scaffold12__45_contigs__length_118688902_pilon/Chromosome_06/g' -e        's/PGA_scaffold11__26_contigs__length_113705405_pilon/Chromosome_07/g' -e        's/PGA_scaffold10__33_contigs__length_111316166_pilon/Chromosome_08/g' -e        's/PGA_scaffold2__11_contigs__length_106646139_pilon/Chromosome_09/g' -e         's/PGA_scaffold24__58_contigs__length_106264627_pilon/Chromosome_10/g' -e        's/PGA_scaffold14__34_contigs__length_102899635_pilon/Chromosome_11/g' -e        's/PGA_scaffold8__32_contigs__length_89699444_pilon/Chromosome_12/g' -e          's/PGA_scaffold29__116_contigs__length_84754732_pilon/Chromosome_13/g' -e        's/PGA_scaffold26__54_contigs__length_84472810_pilon/Chromosome_14/g' -e         's/PGA_scaffold1__39_contigs__length_84299378_pilon/Chromosome_15/g' -e          's/PGA_scaffold21__13_contigs__length_80962586_pilon/Chromosome_16/g' -e         's/PGA_scaffold4__4_contigs__length_72986765_pilon/Chromosome_17/g' -e   's/PGA_scaffold7__2_contigs__length_71745242_pilon/Chromosome_18/g' -e   's/PGA_scaffold25__165_contigs__length_71616974_pilon/Chromosome_19/g' -e     's/PGA_scaffold6__13_contigs__length_68497682_pilon/Chromosome_20/g' -e       's/PGA_scaffold23__54_contigs__length_65758907_pilon/Chromosome_21/g' -e      's/PGA_scaffold13__2_contigs__length_62508242_pilon/Chromosome_22/g' -e       's/PGA_scaffold3__28_contigs__length_61544912_pilon/Chromosome_23/g' -e       's/PGA_scaffold28__153_contigs__length_60942076_pilon/Chromosome_24/g' -e     's/PGA_scaffold30__98_contigs__length_53334967_pilon/Chromosome_25/g' -e      's/PGA_scaffold5__16_contigs__length_52017738_pilon/Chromosome_26/g' -e       's/PGA_scaffold16__41_contigs__length_49197014_pilon/Chromosome_27/g' -e      's/PGA_scaffold15__2_contigs__length_45968509_pilon/Chromosome_28/g' -e       's/PGA_scaffold22__13_contigs__length_42586169_pilon/Chromosome_29/g' -e      's/PGA_scaffold17__79_contigs__length_31058771_pilon/Chromosome_Y/g' -e      's/contig_9118__unscaffolded_pilon/Contig_01/g' -e   's/contig_8137__unscaffolded_pilon/Contig_02/g' -e   's/contig_4527__unscaffolded_pilon/Contig_03/g' -e   's/contig_8733__unscaffolded_pilon/Contig_04/g' -e   's/contig_7110__unscaffolded_pilon/Contig_05/g' -e   's/contig_3257__unscaffolded_pilon/Contig_06/g' -e   's/contig_4328__unscaffolded_pilon/Contig_07/g'     >BisonbisonGenome.fasta
```

### Assembly Stats
Before Polishing
```
---------------- Information for assembly '../../Ready2PolishBisonBison.fasta' ----------------


                                         Number of scaffolds         38
                                     Total size of scaffolds 2677038307
                                            Longest scaffold  159089406
                                           Shortest scaffold       6269
                                 Number of scaffolds > 1K nt         38 100.0%
                                Number of scaffolds > 10K nt         35  92.1%
                               Number of scaffolds > 100K nt         31  81.6%
                                 Number of scaffolds > 1M nt         31  81.6%
                                Number of scaffolds > 10M nt         31  81.6%
                                          Mean scaffold size   70448376
                                        Median scaffold size   71745242
                                         N50 scaffold length  106264627
                                          L50 scaffold count         11
                                         n90 scaffold length   53334967
                                          L90 scaffold count         26
                                                 scaffold %A      29.01
                                                 scaffold %C      21.00
                                                 scaffold %G      20.99
                                                 scaffold %T      28.99
                                                 scaffold %N       0.01
                                         scaffold %non-ACGTN       0.00
                             Number of scaffold non-ACGTN nt          0

                Percentage of assembly in scaffolded contigs     100.0%
              Percentage of assembly in unscaffolded contigs       0.0%
                      Average number of contigs per scaffold       44.1
Average length of break (>25 Ns) between contigs in scaffold        100

                                           Number of contigs       1676
                              Number of contigs in scaffolds       1669
                          Number of contigs not in scaffolds          7
                                       Total size of contigs 2676874507
                                              Longest contig  101595902
                                             Shortest contig        336
                                   Number of contigs > 1K nt       1587  94.7%
                                  Number of contigs > 10K nt        876  52.3%
                                 Number of contigs > 100K nt        459  27.4%
                                   Number of contigs > 1M nt        192  11.5%
                                  Number of contigs > 10M nt         71   4.2%
                                            Mean contig size    1597180
                                          Median contig size      11933
                                           N50 contig length   31677948
                                            L50 contig count         29
                                           n90 contig length    4483411
                                            L90 contig count        121
                                                   contig %A      29.02
                                                   contig %C      21.00
                                                   contig %G      21.00
                                                   contig %T      28.99
                                                   contig %N       0.00
                                           contig %non-ACGTN       0.00
                               Number of contig non-ACGTN nt          0

```
After Polishing
```
---------------- Information for assembly 'ReallySortedPolishedGenome.fasta' ----------------


                                         Number of scaffolds         38
                                     Total size of scaffolds 2676066811
                                            Longest scaffold  158677798
                                           Shortest scaffold       6269
                                 Number of scaffolds > 1K nt         38 100.0%
                                Number of scaffolds > 10K nt         35  92.1%
                               Number of scaffolds > 100K nt         31  81.6%
                                 Number of scaffolds > 1M nt         31  81.6%
                                Number of scaffolds > 10M nt         31  81.6%
                                          Mean scaffold size   70422811
                                        Median scaffold size   71744720
                                         N50 scaffold length  106260314
                                          L50 scaffold count         11
                                         n90 scaffold length   53333170
                                          L90 scaffold count         26
                                                 scaffold %A      29.01
                                                 scaffold %C      21.00
                                                 scaffold %G      20.99
                                                 scaffold %T      28.99
                                                 scaffold %N       0.01
                                         scaffold %non-ACGTN       0.00
                             Number of scaffold non-ACGTN nt          0

                Percentage of assembly in scaffolded contigs     100.0%
              Percentage of assembly in unscaffolded contigs       0.0%
                      Average number of contigs per scaffold       42.1
Average length of break (>25 Ns) between contigs in scaffold         97

                                           Number of contigs       1601
                              Number of contigs in scaffolds       1594
                          Number of contigs not in scaffolds          7
                                       Total size of contigs 2675914959
                                              Longest contig  104210413
                                             Shortest contig         31
                                   Number of contigs > 1K nt       1516  94.7%
                                  Number of contigs > 10K nt        857  53.5%
                                 Number of contigs > 100K nt        453  28.3%
                                   Number of contigs > 1M nt        189  11.8%
                                  Number of contigs > 10M nt         72   4.5%
                                            Mean contig size    1671402
                                          Median contig size      13443
                                           N50 contig length   31677741
                                            L50 contig count         29
                                           n90 contig length    4649286
                                            L90 contig count        119
                                                   contig %A      29.02
                                                   contig %C      21.00
                                                   contig %G      20.99
                                                   contig %T      28.99
                                                   contig %N       0.00
                                           contig %non-ACGTN       0.00
                               Number of contig non-ACGTN nt          0

```

N content
Weird.  Perhaps now we have a better estimate of the gap length than before.
Phase must use really short gaps. Juicer uses 500bp between contigs
```
sed 's/N/\nN/g'  ../../Ready2PolishBisonBison.fasta |grep -c "N"
5000
sed 's/N/\nN/g'  ReallySortedPolishedGenome.fasta |grep -c "N"
10692

```

How many changes did pilon make?
```

wc -l *changes ../*changes ../../*changes |awk '{print $1}' |~/common_scripts/summary.sh
Total:  2,088,968
```

What was the distribution of changes?
The chromosomes that I had to section up to polish had a significantly higher number of changes.  They used the same bam file, but I told pilon to male "all" changes on these.  I was under the impression tha pilon with long reads did not do anything but gap fill and polish.  Perhaps it can do more now.
```
cat *changes ../*changes ../../*changes |sed 's/:/\t/g' |cut -f 1 |sort|uniq -c |less

1 contig_8137__unscaffolded
9 PGA_scaffold0__21_contigs__length_136981730
189 PGA_scaffold10__33_contigs__length_111316166
256 PGA_scaffold11__26_contigs__length_113705405
315 PGA_scaffold12__45_contigs__length_118688902
79 PGA_scaffold13__2_contigs__length_62508242
173 PGA_scaffold1__39_contigs__length_84299378
184 PGA_scaffold14__34_contigs__length_102899635
78 PGA_scaffold15__2_contigs__length_45968509
129 PGA_scaffold16__41_contigs__length_49197014
73 PGA_scaffold17__79_contigs__length_31058771
156 PGA_scaffold18__125_contigs__length_120443455
270 PGA_scaffold19__89_contigs__length_120514514
449535 PGA_scaffold20__53_contigs__length_159089406
133 PGA_scaffold21__13_contigs__length_80962586
189 PGA_scaffold2__11_contigs__length_106646139
52 PGA_scaffold22__13_contigs__length_42586169
128 PGA_scaffold23__54_contigs__length_65758907
235 PGA_scaffold24__58_contigs__length_106264627
164 PGA_scaffold25__165_contigs__length_71616974
159 PGA_scaffold26__54_contigs__length_84472810
346592 PGA_scaffold27__177_contigs__length_126530276
140 PGA_scaffold28__153_contigs__length_60942076
244106 PGA_scaffold29__116_contigs__length_84754732
151 PGA_scaffold30__98_contigs__length_53334967
99 PGA_scaffold3__28_contigs__length_61544912
128 PGA_scaffold4__4_contigs__length_72986765
90 PGA_scaffold5__16_contigs__length_52017738
120 PGA_scaffold6__13_contigs__length_68497682
134 PGA_scaffold7__2_contigs__length_71745242
181 PGA_scaffold8__32_contigs__length_89699444
236 PGA_scaffold9__23_contigs__length_119907400

```
Final Scaffold lengths
```
bioawk -c fastx '{print $name,length($seq)}' BisonbisonGenome.fasta
Chromosome_01   158677798
Chromosome_02   136981415
Chromosome_03   126235408
Chromosome_04   120514051
Chromosome_X    120440677
Chromosome_05   119906478
Chromosome_06   118687993
Chromosome_07   113704451
Chromosome_08   111315593
Chromosome_09   106643488
Chromosome_10   106260314
Chromosome_11   102898069
Chromosome_12   89698773
Chromosome_13   84519474
Chromosome_14   84472242
Chromosome_15   84298642
Chromosome_16   80962018
Chromosome_17   72983808
Chromosome_18   71744720
Chromosome_19   71616551
Chromosome_20   68497122
Chromosome_21   65758387
Chromosome_22   62507939
Chromosome_23   61544365
Chromosome_24   60942040
Chromosome_25   53333170
Chromosome_26   52017487
Chromosome_27   49195502
Chromosome_28   45968161
Chromosome_29   42585968
Chromosome_Y    31056978
Contig_01       27470
Contig_02       21951
Contig_03       16373
Contig_04       11004
Contig_05       7482
Contig_06   7180
Contig_07   6269
```
