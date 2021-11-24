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
Perhaps this is caused by spliced reads.  Removing spliced reads
```
samtools view -h bison_merged_sortedreduced.bam |head -n 20000 |awk 'substr($1,1,1)=="@"' >NosplicedAlignments.SAMHEAD &
samtools view bison_merged_sortedreduced.bam |awk '!($6 ~ /N/) ' >NosplicedAlignments.SAMTAIL &

cat NosplicedAlignments.SAMHEAD NosplicedAlignments.SAMTAIL >NoSplices.sam
samtools view -b -o NoSplices.bam NoSplices.sam
samtools index NoSplices.bam
sed -i 's/bison_merged_sortedreduced.bam/NoSplices.bam/g' HI*
```
Resubmitted and still received the same error.  

### Start targeted pilon
```
ml bioawk; bioawk -c fastx '{print $name, length($seq)}' BisonbisonGenome.fasta >chrom.sizes

ml bedtools2;bedtools makewindows -g chrom.sizes -w 3000000 |awk '{if($2==0) {print $1"\t1\t"$3} else {print $0}}' >Windows.bed
less Windows.bed |sed 's/\t/_/g' |while read line; do mkdir $line"_TEMP"; done

less Windows.bed |sed 's/\t/_/1' |sed 's/\t/_/1' |while read line; do echo "ml pilon ; java -Xmx190g -Djava.io.tmpdir="$line"_TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome BisonbisonGenome.fasta --frags bison_merged_sorted.bam --output "$line".pilon.out --outdir /work/gif/remkv6/Olsen/Bison/30_PolishAllRNA --changes --fix bases --threads 36 --targets "$line" --chunksize 50000";done |sed 's/_/:/13' |sed 's/_/-/13' >TargetedPilon2.sh
```
### Concatenate targeted pilon results
```
ls -1 *_*.changes |sed 's/_/\t/2' |cut -f 1 |sort|uniq|while read line; do echo "ls -1 "$line"*pilon.out.fasta |sort -t _ -k4,4V |tr \"\n\" \" \" |sed 's/^/cat/g' |sed 's/$/> "$line"PILON.fasta/g' >concatenate"$line".sh"; done >Concatenate.sh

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



cat FinishedC*PILON.fasta >RNAPolishedBisonGenome.fasta
sed 's/>/\n>/g'  RNAPolishedBisonGenome.fasta|awk 'NR>1' >FixedRNAPolishedBisonGenome.fasta
```

### Results

Before
```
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
```

After
```
Number of scaffolds         38
Total size of scaffolds 2667846873
   Longest scaffold  155657842
  Shortest scaffold       6253
Number of scaffolds > 1K nt         38 100.0%
Number of scaffolds > 10K nt         35  92.1%
Number of scaffolds > 100K nt         31  81.6%
Number of scaffolds > 1M nt         31  81.6%
Number of scaffolds > 10M nt         31  81.6%
 Mean scaffold size   70206497
Median scaffold size   71689982
N50 scaffold length  106173494
 L50 scaffold count         11
n90 scaffold length   51961207
 L90 scaffold count         26
        scaffold %A      29.02
        scaffold %C      20.99
        scaffold %G      20.99
        scaffold %T      29.00
        scaffold %N       0.01
scaffold %non-ACGTN       0.00
Number of scaffold non-ACGTN nt          0

```


### Evaluate buscos
```

for f in AllBison*part* ; do echo "ml miniconda3; source activate genomethreader;gth -genomic FixedRNAPolishedBisonGenome.fasta -protein  "$f" -gff3out -o ancestralBuscos"${f%.*}".buscoout -force -skipalignmentout " ;done >gth.sh






#need to modify names so they will not be redundant in the gt split output.
ls -1 ancestralB* |awk '{print $1,$1}' |sed 's/-/\t/1' |awk '{print "sed -i s/=/="$2"/g "$3}' |sed "s|s/|'s/|g" |sed "s|/g|/g'|g" >ModNames.sh
sed -i 's/\.buscoout//1' ModNames.sh
sh ModNames.sh

#concatenate gt output
cat  ancestralBusco* >ancestralBusco.gff

#extract the proteins
gffread -g FixedRNAPolishedBisonGenome.fasta ancestralBusco.gff -o delete.gff -y ancestralBusco.proteins.fasta

#run busco protein mode
ln -s ../09_BUSCOComparisons/05_MikadoPrediction/busco_downloads/
ml miniconda3; source activate busco5_env ;busco -i ancestralBusco.proteins.fasta -o buscotest -m prot -l cetartiodactyla_odb10 -c 35 -f
```

### Results
Before
```
--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:22.1%[S:10.5%,D:11.6%],F:16.6%,M:61.3%,n:13335 |
|2944   Complete BUSCOs (C)                       |
|1397   Complete and single-copy BUSCOs (S)       |
|1547   Complete and duplicated BUSCOs (D)        |
|2213   Fragmented BUSCOs (F)                     |
|8178   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |


C:40.0%[S:35.3%,D:4.7%],F:43.1%,M:16.9%,n:255
102     Complete BUSCOs (C)
90      Complete and single-copy BUSCOs (S)
12      Complete and duplicated BUSCOs (D)
110     Fragmented BUSCOs (F)
43      Missing BUSCOs (M)
255     Total BUSCO groups searched

```

After
```
--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:46.2%[S:45.1%,D:1.1%],F:16.5%,M:37.3%,n:13335  |
|6150   Complete BUSCOs (C)                       |
|6008   Complete and single-copy BUSCOs (S)       |
|142    Complete and duplicated BUSCOs (D)        |
|2197   Fragmented BUSCOs (F)                     |
|4988   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |


--------------------------------------------------
|Results from dataset eukaryota_odb10             |
--------------------------------------------------
|C:64.3%[S:61.6%,D:2.7%],F:17.3%,M:18.4%,n:255    |
|164    Complete BUSCOs (C)                       |
|157    Complete and single-copy BUSCOs (S)       |
|7      Complete and duplicated BUSCOs (D)        |
|44     Fragmented BUSCOs (F)                     |
|47     Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------


```

#### Busco ran with augustus after RNA polish
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/07_RNAPolish
ml miniconda3; source activate busco5_env ; busco -i FixedRNAPolishedBisonGenome.fasta -o BisonbisonGenomeLong1RNA1 -m geno --auto-lineage-euk -c 35 -f --long --augustus

--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:98.5%[S:97.3%,D:1.2%],F:0.4%,M:1.1%,n:255      |
|251    Complete BUSCOs (C)                       |
|248    Complete and single-copy BUSCOs (S)       |
|3      Complete and duplicated BUSCOs (D)        |
|1      Fragmented BUSCOs (F)                     |
|3      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:84.8%[S:84.1%,D:0.7%],F:1.7%,M:13.5%,n:13335   |
|11316  Complete BUSCOs (C)                       |
|11217  Complete and single-copy BUSCOs (S)       |
|99     Complete and duplicated BUSCOs (D)        |
|224    Fragmented BUSCOs (F)                     |
|1795   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------
