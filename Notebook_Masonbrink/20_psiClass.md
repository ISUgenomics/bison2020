# Need to create a genome-guided transcriptome with psiclass

### Install
```
ml miniconda3
conda create -n psiclass
source activate psiclass
conda install -c bioconda psiclass

#documentation
https://github.com/splicebox/PsiCLASS
```

### Create assembly
```
/work/gif/remkv6/Olsen/Bison/17_psiClass
```
Create a bed file of confident introns
```
less ../15_AlignRNAseq/SJ.all |awk '$7>2 ||$8>10' |awk '$10>1'|awk '{print $1"\t"$2"\t"$3}' >ConfidentIntrons.bed
```

```
echo "ml miniconda3; source activate psiclass; psiclass -b SRR1659047Aligned.sortedByCoord.out.bam,SRR1659048Aligned.sortedByCoord.out.bam,SRR1659049Aligned.sortedByCoord.out.bam,SRR1659050Aligned.sortedByCoord.out.bam,SRR1659051Aligned.sortedByCoord.out.bam,SRR1659052Aligned.sortedByCoord.out.bam,SRR1659053Aligned.sortedByCoord.out.bam,SRR1659054Aligned.sortedByCoord.out.bam,SRR1659055Aligned.sortedByCoord.out.bam,SRR1659056Aligned.sortedByCoord.out.bam,SRR1659057Aligned.sortedByCoord.out.bam,SRR1659058Aligned.sortedByCoord.out.bam,SRR1659059Aligned.sortedByCoord.out.bam,SRR1659060Aligned.sortedByCoord.out.bam,SRR1659061Aligned.sortedByCoord.out.bam,SRR1659062Aligned.sortedByCoord.out.bam,SRR1659063Aligned.sortedByCoord.out.bam,SRR1659064Aligned.sortedByCoord.out.bam,SRR1659065Aligned.sortedByCoord.out.bam,SRR1659066Aligned.sortedByCoord.out.bam,SRR1659067Aligned.sortedByCoord.out.bam,SRR1659068Aligned.sortedByCoord.out.bam,SRR1659069Aligned.sortedByCoord.out.bam,SRR1659070Aligned.sortedByCoord.out.bam -s ConfidentIntrons.bed -p 36 " >runPSIClass.sh

```
