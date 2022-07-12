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
```
### check stranding of libraries
```
### Get stranding infro
ml bedops

gff2bed <FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.gff3 >FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12

for f in *.out.bam ; do infer_experiment.py -s 1000000 --i $f -r ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12  ;done
```

Results of stranding -- they appear to be unstranded, though the methods in ncbi sra say they are truseq rna stranded.
```
for f in *.out.bam ; do infer_experiment.py -s 1000000 --i $f -r ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12  ;done
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled

This is PairEnd Data
Fraction of reads failed to determine: 0.0162
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4899
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4940
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0165
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4905
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4931
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0162
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4917
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4921
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0165
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4882
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4953
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0179
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4961
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4859
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0174
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4957
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4870
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0174
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4950
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4876
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0174
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4967
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4859
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0110
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4974
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4916
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0108
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4987
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4905
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0130
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4949
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4921
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0115
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4988
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4896
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled

This is PairEnd Data
Fraction of reads failed to determine: 0.0138
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5394
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4468
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0141
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5407
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4452
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0139
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5396
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4465
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0139
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5390
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4471
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0131
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5223
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4646
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0129
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5251
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4620
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled

This is PairEnd Data
Fraction of reads failed to determine: 0.0130
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5227
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4643
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0132
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5234
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4633
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0166
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4999
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4835
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0165
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5041
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4794
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0163
Fraction of reads explained by "1++,1--,2+-,2-+": 0.5075
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4762
Reading reference gene model ../18_RefShannon/FixedRNAPolishedBisonBison.FilteredRefshannonTranscripts.bed12 ... Done
Loading SAM/BAM file ...  Total 1000000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0164
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4987
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4848
```


## Realign RNA to RNA-polished genome using hisat
```
/work/gif/remkv6/Olsen/Bison/34_RealignRNA_toRNAPolishWithHisat

for f in ../33_RealignRNA_toRNAPolish/*fastq.gz; do ln -s $f;done

ln -s ../33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta
cp ../../../Toth/04_Annotation/01_Bimpatiens/05_AlignHisat/runPilon.sh .

hisat2-build FixedRNAPolishedBisonGenome.fasta  FixedRNAPolishedBisonGenome

paste <(ls -1 *_1.fastq.gz) <(ls -1 *_2.fastq.gz) |tr "\t" " " |while read line; do echo "sh runPilon.sh FixedRNAPolishedBisonGenome.fasta "$line; done >HisatAlign.sh

Doublechecked these reads for stranding and they still appear unstranded

Deleted these, as we have started working on busco-fixed genome

```

Deleted these, as we have started working on busco-fixed genome
