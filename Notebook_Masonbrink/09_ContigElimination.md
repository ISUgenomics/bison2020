# Identify contigs that need elimination from the assembly.  
Most of these are likely misassemblies in the genome that could not be place, fragments of misassemblies from JB, read errors that are not true representations of the genome, real contigs that lacked HiC signal, user error, etc.

### Contigs that are redundant with assembly?
```
/work/gif/remkv6/Olsen/Bison/07_ContigPurge
ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta

ml cdbfasta; cdbfasta PGA_assembly.fasta
2941 entries from file PGA_assembly.fasta were indexed in file PGA_assembly.fasta.cidx

bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2<1000000' |wc
  2910    5820   91667
bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2>1000000' |wc
    31      62    1658

bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2<1000000 {print $1}' |cdbyank PGA_assembly.fasta >LittleContigs.fasta
bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2>999999 {print $1}' |cdbyank PGA_assembly.fasta >BigContigs.fasta


ml blast-plus/2.6
makeblastdb -in BigContigs.fasta -dbtype nucl -out BigContigs

fasta-splitter.pl --n-parts 88 LittleContigs.fasta

for f in *part*; do echo "ml blast-plus; blastn -db BigContigs -query  "$f" -num_threads 9 -outfmt 6 -dust no -out "${f%.*}".blastout";done >blast.sh

#split into 88 jobs at 9 threads each
#most of these jobs crashed due to memory shortage.  

Resubmitted requesting 18 threads(half of the cpu node ram, instead of the previous 25%).

Creating merged coordinates for the each set of blasts that finished.  Submitted to nodes, round 1 212Gb, round 2 42Gb
echo "cut -f 1,7,8  Round1BlastsFinished.blastout |uniq|awk '{if(\$2>\$3){print \$1, \$3, \$2} else if(\$3>\$2) {print \$1,\$2, \$3}}' |tr \" \" \"\t\" |sort -k 1,1V -k2,3n |bedtools merge -d 100 -i - >mergedRound1BlastsFinished.bed" >merger1.sh

echo "cut -f 1,7,8  Round2BlastsFinished.blastout |uniq|awk '{if(\$2>\$3){print \$1, \$3, \$2} else if(\$3>\$2) {print \$1,\$2, \$3}}' |tr \" \" \"\t\" |sort -k 1,1V -k2,3n |bedtools merge -d 100 -i - >mergedRound2BlastsFinished.bed" >merger2.sh


#43 of these 99 jobs finished
###########################################################################################
ls -lrth *part*blastout |awk '$5==0 {print $9}' |sed 's/blastout/fasta/g' |tr "\n" " " |awk '{print "cat "$0" >Queries4Round3.fasta"}' |less
cat Queries4Round2.part-11.fasta Queries4Round2.part-12.fasta Queries4Round2.part-13.fasta Queries4Round2.part-14.fasta Queries4Round2.part-15.fasta Queries4Round2.part-16.fasta Queries4Round2.part-20.fasta Queries4Round2.part-02.fasta Queries4Round2.part-22.fasta Queries4Round2.part-23.fasta Queries4Round2.part-24.fasta Queries4Round2.part-27.fasta Queries4Round2.part-28.fasta Queries4Round2.part-29.fasta Queries4Round2.part-30.fasta Queries4Round2.part-31.fasta Queries4Round2.part-32.fasta Queries4Round2.part-33.fasta Queries4Round2.part-35.fasta Queries4Round2.part-36.fasta Queries4Round2.part-39.fasta Queries4Round2.part-42.fasta Queries4Round2.part-46.fasta Queries4Round2.part-48.fasta Queries4Round2.part-51.fasta Queries4Round2.part-53.fasta Queries4Round2.part-55.fasta Queries4Round2.part-57.fasta Queries4Round2.part-58.fasta Queries4Round2.part-59.fasta Queries4Round2.part-60.fasta Queries4Round2.part-64.fasta Queries4Round2.part-65.fasta Queries4Round2.part-67.fasta Queries4Round2.part-69.fasta Queries4Round2.part-71.fasta Queries4Round2.part-07.fasta Queries4Round2.part-73.fasta Queries4Round2.part-72.fasta Queries4Round2.part-76.fasta Queries4Round2.part-74.fasta Queries4Round2.part-75.fasta Queries4Round2.part-78.fasta Queries4Round2.part-79.fasta Queries4Round2.part-83.fasta Queries4Round2.part-80.fasta Queries4Round2.part-85.fasta Queries4Round2.part-86.fasta Queries4Round2.part-89.fasta Queries4Round2.part-90.fasta Queries4Round2.part-09.fasta Queries4Round2.part-92.fasta Queries4Round2.part-98.fasta Queries4Round2.part-99.fasta Queries4Round2.part-97.fasta Queries4Round2.part-10.fasta  >Queries4Round3.fasta
 fasta-splitter.pl --n-parts 99 Queries4Round3.fasta

for f in Queries4Round3.part-* ; do echo "ml blast-plus; blastn -db BigContigs -outfmt 6 -num_threads 36 -culling_limit 1 -query "$f" -out "${f%.*}".blastout" ;done >blast3.sh
```
### Contigs that are repeats
```

```
### Contigs that are contaminants


### 90% of contig length included in the scaffold already
```
#### this is an unfinished copy paste from elk on how to do this.
The blast failed above, so waiting on completion

#get little scaff lengths
bioawk -c fastx '{print $name,length($seq)}' LittleContigs.fasta >LittleScaffLengths.txt
wc LittleScaffLengths.txt
 2910  5820 91667 LittleScaffLengths.txt


*****Waiting on BLAST completion 6/18/21
#get the covered regions of the short scaffolds that are in the large scaffolds
cat *blastout|awk '$12>300'|awk '{print $1,$7,$8}' |awk '{if($2>$3){print $1,$3,$2}else {print $1,$2,$3}}' |sort -k1,1V -k2,2n|tr " " "\t" |bedtools merge -d 1000 >LittleScaffoldRepeatBlastRepMasker.bed


less LittleScaffoldRepeatBlastRepMasker.bed |awk '{print $1}' |while read line; do grep -w $line LittleScaffLengths.txt;done |paste - LittleScaffoldRepeatBlastRepMasker.bed >ScaffLengthLittleScaffoldRepeatBlastRepMasker.bedlike

awk -v lengths=0 '{if(name==$1) {count=($5-$4)+count;lengths=$2;name=$1} else if($1!=name) {print name,lengths,count;name=$1;lengths=$2;count=0;count=count+($5-$4)} }' ScaffLengthLittleScaffoldRepeatBlastRepMasker.bedlike >List2refine.bedlike


#How many have at least 90% of their length contained in a pseudomolecule
less List2refine.bedlike  |awk '$3>($2*.9)' |wc
    151     451    5086
```
