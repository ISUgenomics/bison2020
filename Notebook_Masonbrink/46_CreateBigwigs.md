# Create bigwigs for bison so I can determine if gene calls are good or bad. 

### Softlink files
```
/work/gif3/masonbrink/Olsen/01_Bison/04_CreateFeatureChart/01_MakeMergedBamAndBW

for f in /work/gif/remkv6/Olsen/Bison/39_Expression/*out.bam; do ln -s $f;done |wc
```

### Merge RNAseq
```
#merge the RNA-seq files
ml samtools; samtools merge -@ 36  -b bam.list MergedRNA.bam ;samtools sort -o MergedRNA_sorted.bam -T TEMP  --threads 24   MergedRNA.bam;samtools index MergedRNA_sorted.bam
```
### Reduce the bam coverage to 300 reads max per locus
```
ml openjdk/11.0.17_8-ixtfxgw; ml samtools;java -Djava.io.tmpdir=TEMP/ -Xmx180g -jar ~/common_scripts/jvarkit/dist/sortsamrefname.jar --samoutputformat BAM MergedRNA_sorted.bam |java -jar ~/common_scripts/jvarkit/dist/biostar154220.jar  --samoutputformat BAM -n 300 |samtools sort -o ReducedMergedRNA_sorted.bam -
```

### Create Bigwig at 1bp resolution -- all reads
```
ml miniconda3;source activate deeptools;bamCoverage -b MergedRNA_sorted.bam -bs 1 -p 36 -of bigwig -o MergedRNA_sorted.bw
```

### Create a bigwig that represents spliced reads only
```
echo "ml samtools ;samtools view -h MergedRNA_sorted.bam |awk '\$0 ~ /^@/ || \$6 ~ /N/' | samtools view -b > MergedRNASpliced_sorted.bam" >FilterSplices.sh
echo "ml miniconda3;source activate deeptools;bamCoverage -b MergedRNASpliced_sorted.bam -bs 1 -p 36 -of bigwig -o MergedRNASpliced_sorted.bw" >>FilterSplices.sh


```