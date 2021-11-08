# Polish bison genome with hiC threads

gene calls were terrible, need to polish the genome another way

```
/work/gif/remkv6/Olsen/Bison/27_PolishAgain

for f in ../28_NanopolishPolishing/BisonbisonGenome.fasta.* ; do ln -s $f;done
ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
ln -s ../06_Juicer/01_RunJuicer/fastq/hic_R1.fastq
ln -s ../06_Juicer/01_RunJuicer/fastq/hic_R2.fastq


mkdir tmp
mkdir tmp2
ml bwa; bwa mem BisonbisonGenome.fasta hic_R1.fastq >hic_R1.sam ;ml samtools; samtools view --threads 32 -b -o hic_R1.bam hic_R1.sam ; samtools sort -m 2G -o hic_R1_sorted.bam -T tmp hic_R1.bam; samtools index hic_R1_sorted.bam
ml bwa; bwa mem BisonbisonGenome.fasta hic_R2.fastq >hic_R2.sam ;ml samtools; samtools view --threads 32 -b -o hic_R2.bam hic_R2.sam ; samtools sort -m 2G -o hic_R2_sorted.bam -T tmp2 hic_R2.bam; samtools index hic_R2_sorted.bam

#this did not finish
```

### Accepting the large alignments as is from 48hrs.  Trim and concatenate.
```
sed -i '$d' hic_R2.sam  >Trimmedhic_R2.sam &
sed  '$d' hic_R1.sam  |awk 'substr($1,1,1)!="#"' >Trimmedhic_R1.tail &

ml samtools
mkdir TEMP
cat Trimmedhic_R2.sam Trimmedhic_R1.tail >AllHIC.sam
samtools view --threads 24 -b -o AllHIC.bam AllHIC.sam
samtools sort -o  AllHIC_sorted.bam  -T TEMP --threads 24  AllHIC.bam
sh runBamCoverageCap.sh AllHIC_sorted.bam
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
### Run pilon with aligned Reads
```
module load pilon
java -Xmx120g -Djava.io.tmpdir=TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome BisonbisonGenome.fasta --unpaired AllHIC_sortedreduced.bam --output BisonbisonGenome.Pilon.fasta --outdir /work/gif/remkv6/Olsen/Bison/27_PolishAgain --changes --fix bases --threads 18 --mingap 0 --chunksize 100000
```


### Split the fasta sequences and run pilon on each split
```
~/common_scripts/fasta-splitter.pl --n-parts 34 BisonbisonGenome.fasta


for f in *part*; do mkdir ${f}TEMP ;echo "ml pilon; java -Xmx120g -Djava.io.tmpdir="${f}"TEMP -jar /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/pilon-1.22-s7zrot6o5yqjh6oxpdxsxcdiswpjioyy/bin/pilon-1.22.jar --genome "$f"  --unpaired bison_merged_sortedreduced.bam --output "${f%.*}".out --outdir /work/gif/remkv6/Olsen/Bison/27_PolishAgain --changes --fix bases --threads 18 --mingap 0 --chunksize 10000" ;done >HICPilon.sh

```


### How many changes were made to the genome?
```
cat *changes |wc
4102243 16408972 234781287
```
4.1Mb hmm.  


### How does this affect buscos?
```
/work/gif/remkv6/Olsen/Bison/27_PolishAgain

cat *out.fasta >HICPolishBisonbisonGenome.fasta

#get all ancestral proteins and align (~13.5k proteins)
cat /work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/05_MikadoPrediction/busco_downloads/lineages/*/ancestral >AllBisonBuscoAncestral.fasta

fasta-splitter.pl --n-parts 27 AllBisonBuscoAncestral.fasta

for f in AllBisonBusco*part* ; do echo "ml miniconda3; source activate genomethreader;gth -genomic HICPolishBisonbisonGenome.fasta -protein  "$f" -gff3out -o ancestralBuscos"${f%.*}" -force -skipalignmentout " ;done >gth.sh






#need to modify names so they will not be redundant in the gt split output.
ls -1 ancestralB* |awk '{print $1,$1}' |sed 's/-/\t/1' |awk '{print "sed -i s/=/="$2"/g "$3}' |sed "s|s/|'s/|g" |sed "s|/g|/g'|g" >ModNames.sh
sh ModNames.sh

#concatenate gt output
cat  ancestralBusco* >ancestralBusco.gff

#extract the proteins
gffread -g HICPolishBisonbisonGenome.fasta ancestralBusco.gff -o delete.gff -y ancestralBusco.proteins.fasta

#run busco protein mode
ln -s ../09_BUSCOComparisons/05_MikadoPrediction/busco_downloads/
ml miniconda3; source activate busco5_env ;busco -i CatBuscosprotein.fasta -o buscotest -m prot -l cetartiodactyla_odb10 -c 35 -f
```


### Results of polishing
Before
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/05_MikadoPrediction
ml miniconda3; source activate busco5_env ; busco -i ModCollapsedmikadoprepared.proteins.fasta -oCetModCollapsedBusco -m prot -l cetartiodactyla_odb10 -c 36 -f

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

```

After
```
ml miniconda3; source activate busco5_env;busco -i ancestralBusco.proteins.fasta -o buscotest -m prot -l cetartiodactyla_odb10 -c 36 -f

       |Results from dataset cetartiodactyla_odb10       |
       --------------------------------------------------
       |C:23.3%[S:22.5%,D:0.8%],F:15.6%,M:61.1%,n:13335  |
       |3108   Complete BUSCOs (C)                       |
       |3000   Complete and single-copy BUSCOs (S)       |
       |108    Complete and duplicated BUSCOs (D)        |
       |2075   Fragmented BUSCOs (F)                     |
       |8152   Missing BUSCOs (M)                        |
       |13335  Total BUSCO groups searched               |
       --------------------------------------------------

```
