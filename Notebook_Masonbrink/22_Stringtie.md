# Need to create a genome-guided transcriptome with stringtie


### Installation
```
/work/gif/remkv6/Olsen/Bison/19_Stringtie


ln -s ../33_RealignRNA_toRNAPolish/RenamedFixedRNAPolishedBisonGenome.fasta
ln -s ../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam
ln -s ../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam.bai
```

run stringtie
```
ml stringtie; stringtie -o Stringtie.gtf -p 36 MergedRNA_sorted.bam
```

### Results
```
less Stringtie.gtf |awk '$3=="transcript"' |wc
 408485 7352730 69620699
```
