# Create a stats table of all genomes and annotations that were used in this study 


### Genome Statistics
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/

#this is all of the comparative genomes with a sus scrofa and capra hircus assembly that were not used and needed removed
for f in *Genome.fasta CervusCanadensisGenomeSoftmasked.fa *fna; do echo "new_Assemblathon.pl "$f" >>GenomeStats.txt";done >GenomeStats.sh

cd 01_GenomeThreaderAlignments/01_TruncatedAlignment/02_SwapChircus/
new_Assemblathon.pl GCF_001704415.2_ARS1.2_genomic.fna >> ../../../GenomeStats.txt

cd ../03_SwapSusScrofa/
new_Assemblathon.pl GCF_000003025.6_Sscrofa11.1_genomic.fna >> ../../../GenomeStats.txt

cd /work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/01_StroupeBison

new_Assemblathon.pl StroupeBison.fasta >> ../../09_DuplicationInvestigation/GenomeStats.txt

/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/02_OppenheimerBison
new_Assemblathon.pl OppenheimerBison.fasta >> ../../09_DuplicationInvestigation/GenomeStats.txt
```


### Annotation Statistics



**Correct sus scrofa annotation**
```
awk '$3=="mRNA"' GCF_000003025.6_Sscrofa11.1_genomic.gff |wc
  63581 2890864 32072077
(AGAT) remkv6@nova19-biocrunch-10 [/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa] $ awk '$3=="gene"' GCF_000003025.6_Sscrofa11.1_genomic.gff |wc
  27304  259171 4472460
(AGAT) remkv6@nova19-biocrunch-10 [/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa] $ awk '$3=="exon"' GCF_000003025.6_Sscrofa11.1_genomic.gff |wc
 971733 16242278 268494755
```



### Get repeat content per scaffold
```
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes

awk -F'\t' '$2=="RepeatMasker" {r=$9; sub(/^.*#/,"",r); sub(/;.*/,"",r); l=$5-$4+1; bp[$1 SUBSEP r]+=l; total[$1]+=l} END{OFS="\t"; for(k in bp){split(k,a,SUBSEP); print a[1],a[2],bp[k],total[a[1]],100*bp[k]/total[a[1]]}}' target_repeats.gff3 | sort -k1,1 -k3,3nr | awk 'BEGIN{OFS="\t"; print "Scaffold","Rank","Repeat","Repeat_bp","Total_repeat_bp","Percent_of_repeats"} $1!=s{s=$1;n=0} ++n<=3{printf "%s\t%d\t%s\t%d\t%d\t%.2f\n",$1,n,$2,$3,$4,$5}'
```
