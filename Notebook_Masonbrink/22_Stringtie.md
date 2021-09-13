# Need to create a genome-guided transcriptome with stringtie


### Installation
```
/work/gif/remkv6/Olsen/Bison/19_Stringtie


ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
for f in ../15_AlignRNAseq/*bam; do ln -s $f;done
for f in ../15_AlignRNAseq/*bam.bai; do ln -s $f;done
```

run stringtie
```
echo "ml stringtie; stringtie SRR1659047Aligned.sortedByCoord.out.bam SRR1659048Aligned.sortedByCoord.out.bam SRR1659049Aligned.sortedByCoord.out.bam SRR1659050Aligned.sortedByCoord.out.bam SRR1659051Aligned.sortedByCoord.out.bam SRR1659052Aligned.sortedByCoord.out.bam SRR1659053Aligned.sortedByCoord.out.bam SRR1659054Aligned.sortedByCoord.out.bam SRR1659055Aligned.sortedByCoord.out.bam SRR1659056Aligned.sortedByCoord.out.bam SRR1659057Aligned.sortedByCoord.out.bam SRR1659058Aligned.sortedByCoord.out.bam SRR1659059Aligned.sortedByCoord.out.bam SRR1659060Aligned.sortedByCoord.out.bam SRR1659061Aligned.sortedByCoord.out.bam SRR1659062Aligned.sortedByCoord.out.bam SRR1659063Aligned.sortedByCoord.out.bam SRR1659064Aligned.sortedByCoord.out.bam SRR1659065Aligned.sortedByCoord.out.bam SRR1659066Aligned.sortedByCoord.out.bam SRR1659067Aligned.sortedByCoord.out.bam SRR1659068Aligned.sortedByCoord.out.bam SRR1659069Aligned.sortedByCoord.out.bam SRR1659070Aligned.sortedByCoord.out.bam -o Stringtie.gtf -p 36" >stringtie.sh
```


### Results
```

less Stringtie.gtf |awk '$3=="transcript"' |wc
 136552 2457936 22317996

```
