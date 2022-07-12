# Get expression estimates for Bison genes


### Align with star
```
ml star;STAR  --runMode genomeGenerate --genomeDir /work/gif/remkv6/Olsen/Bison/39_Expression/ --genomeFastaFiles BuscoFixedChrs.fasta

for f in *_1.fastq.gz; do echo "ml star;STAR --runMode alignReads --outSAMtype BAM SortedByCoordinate --readFilesCommand zcat --genomeDir /work/gif/remkv6/Olsen/Bison/39_Expression/ --outFileNamePrefix  "${f%*_1.fastq.gz}" --readFilesIn  "$f" "${f%*_1.fastq.gz}"_2.fastq.gz";done >AlignStar.sh
```


### Get counts
```
for f in *bam; do echo "ml subread; featureCounts -T 36 -t gene  -g ID -a FinalBisonAnnot.gff3 -o "${f%%.*}"Gene_counts.txt "$f ;done

```
