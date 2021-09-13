# Need to create a genome-guided transcriptome with psiclass

### Install
Failed conda install -- constant segmentation faults
```
#ml miniconda3
#conda create -n psiclass
#source activate psiclass
#conda install -c bioconda psiclass
##had todownload the filter splice sites scripts and add to psiclass conda bin
#also had to install the derelict version of samtools
#conda install -c bioconda/label/cf201901 samtools
#The install could not find samtools, so softlinked
#cd /work/gif/remkv6/Software/.conda/envs/psiclass/bin/
#ln -s /work/gif/remkv6/Olsen/Bison/17_psiClass/PsiCLASS/samtools-0.1.19/
```
Current installation
```
/work/gif/remkv6/Olsen/Bison/17_psiClass
git clone https://github.com/splicebox/PsiCLASS.git
cd PsiCLASS.git
make

Added a line to .bashrc
export PATH="/work/gif/remkv6/Olsen/Bison/17_psiClass/psiclass/:$PATH"
source ~/.bashrc

```
Documentation
https://github.com/splicebox/PsiCLASS


### Create assembly
```
/work/gif/remkv6/Olsen/Bison/17_psiClass
```
Create a bed file of confident introns
```
less ../15_AlignRNAseq/SJ.all |awk '$7>2 ||$8>10' |awk '$10>1'|awk '{print $1"\t"$2"\t"$3}' >ConfidentIntrons.bed
```

Convert the bam files to have the XS flag.   These scripts did not come with the conda installation
```
git clone https://github.com/splicebox/PsiCLASS
cd PsiCLASS; make
for f in *bam; do echo "ml miniconda; source activate psiclass; ml samtools; samtools view -h "$f" | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >"${f%%.*}"XS.bam";done

```
the above script creates these
```
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659047Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659047AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659048Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659048AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659049Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659049AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659050Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659050AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659051Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659051AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659052Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659052AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659053Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659053AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659054Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659054AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659055Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659055AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659056Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659056AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659057Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659057AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659058Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659058AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659059Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659059AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659060Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659060AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659061Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659061AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659062Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659062AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659063Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659063AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659064Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659064AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659065Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659065AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659066Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659066AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659067Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659067AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659068Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659068AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659069Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659069AlignedXS.bam
ml miniconda; source activate psiclass; ml samtools; samtools view -h SRR1659070Aligned.sortedByCoord.out.bam | ./PsiCLASS/addXS BisonbisonGenome.fasta |samtools view -bS - >SRR1659070AlignedXS.bam

```

index the bams
```
ml samtools
for f in *bam; do samtools index $f;done
```

runpsiClass -- failed attempt when not adding the XS flag
```
echo "ml miniconda3; source activate psiclass; psiclass -b SRR1659047Aligned.sortedByCoord.out.bam,SRR1659048Aligned.sortedByCoord.out.bam,SRR1659049Aligned.sortedByCoord.out.bam,SRR1659050Aligned.sortedByCoord.out.bam,SRR1659051Aligned.sortedByCoord.out.bam,SRR1659052Aligned.sortedByCoord.out.bam,SRR1659053Aligned.sortedByCoord.out.bam,SRR1659054Aligned.sortedByCoord.out.bam,SRR1659055Aligned.sortedByCoord.out.bam,SRR1659056Aligned.sortedByCoord.out.bam,SRR1659057Aligned.sortedByCoord.out.bam,SRR1659058Aligned.sortedByCoord.out.bam,SRR1659059Aligned.sortedByCoord.out.bam,SRR1659060Aligned.sortedByCoord.out.bam,SRR1659061Aligned.sortedByCoord.out.bam,SRR1659062Aligned.sortedByCoord.out.bam,SRR1659063Aligned.sortedByCoord.out.bam,SRR1659064Aligned.sortedByCoord.out.bam,SRR1659065Aligned.sortedByCoord.out.bam,SRR1659066Aligned.sortedByCoord.out.bam,SRR1659067Aligned.sortedByCoord.out.bam,SRR1659068Aligned.sortedByCoord.out.bam,SRR1659069Aligned.sortedByCoord.out.bam,SRR1659070Aligned.sortedByCoord.out.bam -s ConfidentIntrons.bed -p 36 " >runPSIClass.sh
```
runpsiclass with added XS flag and using portcullis junction prediction
```
ln -s ../20_Portcullis/portcullis_out/3-filt/TrustedSplicingJunctions.bed

ml miniconda3; source activate psiclass; psiclass -b SRR1659047Aligned.sortedByCoord.out.bam,SRR1659047AlignedXS.bam,SRR1659048Aligned.sortedByCoord.out.bam,SRR1659048AlignedXS.bam,SRR1659049Aligned.sortedByCoord.out.bam,SRR1659049AlignedXS.bam,SRR1659050Aligned.sortedByCoord.out.bam,SRR1659050AlignedXS.bam,SRR1659051Aligned.sortedByCoord.out.bam,SRR1659051AlignedXS.bam,SRR1659052Aligned.sortedByCoord.out.bam,SRR1659052AlignedXS.bam,SRR1659053Aligned.sortedByCoord.out.bam,SRR1659053AlignedXS.bam,SRR1659054Aligned.sortedByCoord.out.bam,SRR1659054AlignedXS.bam,SRR1659055Aligned.sortedByCoord.out.bam,SRR1659055AlignedXS.bam,SRR1659056Aligned.sortedByCoord.out.bam,SRR1659056AlignedXS.bam,SRR1659057Aligned.sortedByCoord.out.bam,SRR1659057AlignedXS.bam,SRR1659058Aligned.sortedByCoord.out.bam,SRR1659058AlignedXS.bam,SRR1659059Aligned.sortedByCoord.out.bam,SRR1659059AlignedXS.bam,SRR1659060Aligned.sortedByCoord.out.bam,SRR1659060AlignedXS.bam,SRR1659061Aligned.sortedByCoord.out.bam,SRR1659061AlignedXS.bam,SRR1659062Aligned.sortedByCoord.out.bam,SRR1659062AlignedXS.bam,SRR1659063Aligned.sortedByCoord.out.bam,SRR1659063AlignedXS.bam,SRR1659064Aligned.sortedByCoord.out.bam,SRR1659064AlignedXS.bam,SRR1659065Aligned.sortedByCoord.out.bam,SRR1659065AlignedXS.bam,SRR1659066Aligned.sortedByCoord.out.bam,SRR1659066AlignedXS.bam,SRR1659067Aligned.sortedByCoord.out.bam,SRR1659067AlignedXS.bam,SRR1659068Aligned.sortedByCoord.out.bam,SRR1659068AlignedXS.bam,SRR1659069Aligned.sortedByCoord.out.bam,SRR1659069AlignedXS.bam,SRR1659070Aligned.sortedByCoord.out.bam,SRR1659070AlignedXS.bam -s TrustedSplicingJunctions.bed -p 36

```
### Results
```
#number of transcripts
less psiclass_vote.gtf |awk '$3=="transcript"' |wc
 30967  619340 6103283

```
