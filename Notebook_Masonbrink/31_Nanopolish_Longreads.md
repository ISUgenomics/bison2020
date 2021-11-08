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
outname="${Reads%.*}_${Genome%.*}_minimap2.sam"
module load minimap2
minimap2 -x map-ont -k15 -a -t 36 $Genome $Reads > ${outname}
mkdir ${Reads%.*}dir; ml samtools
samtools view -b -o ${outname%.*}.bam ${outname}
samtools sort -o ${outname%.*}_sorted.bam -T ${Reads%.*}dir --threads 24 ${outname%.*}.bam
samtools index  ${outname%.*}_sorted.bam
```


### Start targeted pilon
```
ml bioawk; bioawk -c fastx '{print $name, length($seq)}' BisonbisonGenome.fasta >chrom.sizes

ml bedtools2;bedtools makewindows -g chrom.sizes -w 3000000 |awk '{if($2==0) {print $1"\t1\t"$3} else {print $0}}' >Windows.bed
less Windows.bed |sed 's/\t/_/g' |while read line; do mkdir $line"_TEMP"; done

less Windows.bed |sed 's/\t/_/1' |sed 's/\t/_/1' |while read line; do echo "ml pilon ; java -Xmx190g -Djava.io.tmpdir="$line"_TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome BisonbisonGenome.fasta --unpaired AllNanoporeReads_BisonbisonGenome_sorted.bam --output "$line".pilon.out --outdir /work/gif/remkv6/Olsen/Bison/28_NanopolishPolishing --changes --fix all --threads 36 --targets "$line" --chunksize 50000";done >TargetedPilon2.sh
awk '{print "sed -i  s/"$1"_"$2"_"$3"/"$1":"$2"-"$3"/g TargetedPilon2.sh"}' Windows.bed |sed "s|s/|'s/|g" |sed "s|/g|/3'|g" >fixtargets.sh
sh fixtargets.sh


```





### Concatenate targeted pilon results
```
13 jobs did not finish and I had to leave unchanged.  making replacement missing fastas for the final concatenation

samtools faidx BisonbisonGenome.fasta Chromosome_01:1-3000000 > Chromosome_01_1_3000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_03:120000000-123000000 > Chromosome_03_120000000_123000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_03:123000000-126000000 > Chromosome_03_123000000_126000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_03:126000000-126235408 > Chromosome_03_126000000_126235408.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_04:1-3000000 > Chromosome_04_1_3000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_04:3000000-6000000 > Chromosome_04_3000000_6000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_06:111000000-114000000 > Chromosome_06_111000000_114000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_24:57000000-60000000 > Chromosome_24_57000000_60000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_24:60000000-60942040 > Chromosome_24_60000000_60942040.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_27:45000000-48000000 > Chromosome_27_45000000_48000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_Y:3000000-6000000 > Chromosome_Y_3000000_6000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_Y:6000000-9000000 > Chromosome_Y_6000000_9000000.pilon.out
samtools faidx BisonbisonGenome.fasta Chromosome_Y:9000000-12000000 > Chromosome_Y_9000000_12000000.pilon.out



ls -1 *_*.changes |sed 's/_/\t/2' |cut -f 1 |sort|uniq|while read line; do echo "ls -1 "$line"*pilon.out.fasta |sort -t _ -k4,4V |tr \"\n\" \" \" |sed 's/^/cat /g' |sed 's/$/> "$line"PILON.fasta/g' >concatenate"$line".sh"; done >Concatenate.sh

for f in concatenateC*; do sh $f;done


# get rid of extra fasta headers and concatenate sequence, note due to the process substitution, these scripts will have to be pasted in.
ls -1 *PILON.fasta |while read line; do echo "grep -v \">\" "$line" |sed '/^$/d' |tr \"\n\" \" \" |sed 's/ //g' |cat <(awk 'NR==1' "$line" ) - |fold -w 60 >Finished"$line;done >ReneamedConcat.sh

grep -v ">" Chromosome_01PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_01PILON.fasta ) - |fold -w 60 >FinishedChromosome_01PILON.fasta
grep -v ">" Chromosome_02PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_02PILON.fasta ) - |fold -w 60 >FinishedChromosome_02PILON.fasta
grep -v ">" Chromosome_03PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_03PILON.fasta ) - |fold -w 60 >FinishedChromosome_03PILON.fasta
grep -v ">" Chromosome_04PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_04PILON.fasta ) - |fold -w 60 >FinishedChromosome_04PILON.fasta
grep -v ">" Chromosome_05PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_05PILON.fasta ) - |fold -w 60 >FinishedChromosome_05PILON.fasta
grep -v ">" Chromosome_06PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_06PILON.fasta ) - |fold -w 60 >FinishedChromosome_06PILON.fasta
grep -v ">" Chromosome_07PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_07PILON.fasta ) - |fold -w 60 >FinishedChromosome_07PILON.fasta
grep -v ">" Chromosome_08PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_08PILON.fasta ) - |fold -w 60 >FinishedChromosome_08PILON.fasta
grep -v ">" Chromosome_09PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_09PILON.fasta ) - |fold -w 60 >FinishedChromosome_09PILON.fasta
grep -v ">" Chromosome_10PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_10PILON.fasta ) - |fold -w 60 >FinishedChromosome_10PILON.fasta
grep -v ">" Chromosome_11PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_11PILON.fasta ) - |fold -w 60 >FinishedChromosome_11PILON.fasta
grep -v ">" Chromosome_12PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_12PILON.fasta ) - |fold -w 60 >FinishedChromosome_12PILON.fasta
grep -v ">" Chromosome_13PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_13PILON.fasta ) - |fold -w 60 >FinishedChromosome_13PILON.fasta
grep -v ">" Chromosome_14PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_14PILON.fasta ) - |fold -w 60 >FinishedChromosome_14PILON.fasta
grep -v ">" Chromosome_15PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_15PILON.fasta ) - |fold -w 60 >FinishedChromosome_15PILON.fasta
grep -v ">" Chromosome_16PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_16PILON.fasta ) - |fold -w 60 >FinishedChromosome_16PILON.fasta
grep -v ">" Chromosome_17PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_17PILON.fasta ) - |fold -w 60 >FinishedChromosome_17PILON.fasta
grep -v ">" Chromosome_18PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_18PILON.fasta ) - |fold -w 60 >FinishedChromosome_18PILON.fasta
grep -v ">" Chromosome_19PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_19PILON.fasta ) - |fold -w 60 >FinishedChromosome_19PILON.fasta
grep -v ">" Chromosome_20PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_20PILON.fasta ) - |fold -w 60 >FinishedChromosome_20PILON.fasta
grep -v ">" Chromosome_21PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_21PILON.fasta ) - |fold -w 60 >FinishedChromosome_21PILON.fasta
grep -v ">" Chromosome_22PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_22PILON.fasta ) - |fold -w 60 >FinishedChromosome_22PILON.fasta
grep -v ">" Chromosome_23PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_23PILON.fasta ) - |fold -w 60 >FinishedChromosome_23PILON.fasta
grep -v ">" Chromosome_24PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_24PILON.fasta ) - |fold -w 60 >FinishedChromosome_24PILON.fasta
grep -v ">" Chromosome_25PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_25PILON.fasta ) - |fold -w 60 >FinishedChromosome_25PILON.fasta
grep -v ">" Chromosome_26PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_26PILON.fasta ) - |fold -w 60 >FinishedChromosome_26PILON.fasta
grep -v ">" Chromosome_27PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_27PILON.fasta ) - |fold -w 60 >FinishedChromosome_27PILON.fasta
grep -v ">" Chromosome_28PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_28PILON.fasta ) - |fold -w 60 >FinishedChromosome_28PILON.fasta
grep -v ">" Chromosome_29PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_29PILON.fasta ) - |fold -w 60 >FinishedChromosome_29PILON.fasta
grep -v ">" Chromosome_XPILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_XPILON.fasta ) - |fold -w 60 >FinishedChromosome_XPILON.fasta
grep -v ">" Chromosome_YPILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Chromosome_YPILON.fasta ) - |fold -w 60 >FinishedChromosome_YPILON.fasta
grep -v ">" Contig_01PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_01PILON.fasta ) - |fold -w 60 >FinishedContig_01PILON.fasta
grep -v ">" Contig_02PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_02PILON.fasta ) - |fold -w 60 >FinishedContig_02PILON.fasta
grep -v ">" Contig_03PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_03PILON.fasta ) - |fold -w 60 >FinishedContig_03PILON.fasta
grep -v ">" Contig_04PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_04PILON.fasta ) - |fold -w 60 >FinishedContig_04PILON.fasta
grep -v ">" Contig_05PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_05PILON.fasta ) - |fold -w 60 >FinishedContig_05PILON.fasta
grep -v ">" Contig_06PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_06PILON.fasta ) - |fold -w 60 >FinishedContig_06PILON.fasta
grep -v ">" Contig_07PILON.fasta |sed '/^$/d' |tr "\n" " " |sed 's/ //g' |cat <(awk 'NR==1' Contig_07PILON.fasta ) - |fold -w 60 >FinishedContig_07PILON.fasta



cat FinishedC*PILON.fasta|sed 's/>/\n>/g'|awk 'NR>1' >LongRead2PolishedBisonGenome.fasta
```


### Run busco to test
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/06_PilonPolishLong2
cp  ../04_PilonPolishing/busco_0.sub .
ln -s ../04_PilonPolishing/busco_downloads/
ln -s ../../28_NanopolishPolishing/LongRead2PolishedBisonGenome.fasta


ml miniconda3; source activate busco5_env ; busco -i LongRead2PolishedBisonGenome.fasta -o BisonbisonGenomeLong2 -m geno --auto-lineage-euk -c 35 -f --long

```
