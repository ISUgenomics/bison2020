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
```
