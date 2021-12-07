# Polishing the genome with RNA went really well, so need to reannotate the genome.


### Create database and align, index
```
/work/gif/remkv6/Olsen/Bison/33_RealignRNA_toRNAPolish
ln -s /work/gif/remkv6/Olsen/Bison/30_PolishAllRNA/FixedRNAPolishedBisonGenome.fasta

ml star;STAR  --runMode genomeGenerate --genomeDir /work/gif/remkv6/Olsen/Bison/33_RealignRNA_toRNAPolish --genomeFastaFiles FixedRNAPolishedBisonGenome.fasta

for f in  ../15_AlignRNAseq/*fastq.gz; do ln -s $f;done

for f in *_1.fastq.gz; do echo "ml star;STAR --runMode alignReads --outSAMtype BAM SortedByCoordinate --readFilesCommand zcat --genomeDir /work/gif/remkv6/Olsen/Bison/33_RealignRNA_toRNAPolish --outFileNamePrefix  "${f%*_1.fastq.gz}" --readFilesIn  "$f" "${f%*_1.fastq.gz}"_2.fastq.gz; ml samtools; samtools index "${f%*_1.fastq.gz}"Aligned.sortedByCoord.out.bam ";done >AlignStar.sh
```


### Merge the bams
```
ls -lrth *out.bam |awk '$5!="0"{print $9}' >bam.list
mkdir TEMP
echo "ml samtools; samtools merge -@ 24  -b bam.list MergedRNA.bam ;samtools sort -o MergedRNA_sorted.bam -T TEMP  --threads 36   MergedRNA.bam " >samMergeBams.sh

ml samtools; samtools index MergedRNA_sorted.bam
```
### Distribute files for transcriptome assembly
```
chmod g+rwx MergedRNA_sorted.bam.bai
chmod g+rwx MergedRNA_sorted.bam
chmod g+rwx FixedRNAPolishedBisonGenome.fasta

#bam file
/work/gif/remkv6/Olsen/Bison/33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam
#bam file index
/work/gif/remkv6/Olsen/Bison/33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam.bai
#genome file
/work/gif/remkv6/Olsen/Bison/33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta
