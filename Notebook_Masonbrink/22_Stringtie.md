# Need to create a genome-guided transcriptome with stringtie


### Installation
```
/work/gif/remkv6/Olsen/Bison/19_Stringtie


ln -s ../33_RealignRNA_toRNAPolish/RenamedFixedRNAPolishedBisonGenome.fasta
ln -s ../17_psiClass/MergedRNA_sortedXS.bam
ln -s ../17_psiClass/MergedRNA_sortedXS.bam.bai
```

run stringtie
```
ml stringtie; stringtie -o Stringtie.gtf -p 36 MergedRNA_sortedXS.bam
```

### Results
```
less Stringtie.gtf |awk '$3=="transcript"' |wc
 301913 5434434 51402109

```
