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

```
### Contigs that are repeats
```

```
### Contigs that are contaminants


### 90% of contig length included in the scaffold already
```
#get little scaff lengths
bioawk -c fastx '{print $name,length($seq)}' LittleContigs.fasta >LittleScaffLengths.txt
wc LittleScaffLengths.txt
 2910  5820 91667 LittleScaffLengths.txt

#get the covered regions of the short scaffolds that are in the large scaffolds
cat *blastout|awk '$12>300'|awk '{print $1,$7,$8}' |awk '{if($2>$3){print $1,$3,$2}else {print $1,$2,$3}}' |sort -k1,1V -k2,2n|tr " " "\t" |bedtools merge -d 1000 >LittleScaffoldRepeatBlastRepMasker.bed


less LittleScaffoldRepeatBlastRepMasker.bed |awk '{print $1}' |while read line; do grep -w $line LittleScaffLengths.txt;done |paste - LittleScaffoldRepeatBlastRepMasker.bed >ScaffLengthLittleScaffoldRepeatBlastRepMasker.bedlike

awk -v lengths=0 '{if(name==$1) {count=($5-$4)+count;lengths=$2;name=$1} else if($1!=name) {print name,lengths,count;name=$1;lengths=$2;count=0;count=count+($5-$4)} }' ScaffLengthLittleScaffoldRepeatBlastRepMasker.bedlike >List2refine.bedlike


#How many have at least 90% of their length contained in a pseudomolecule
less List2refine.bedlike  |awk '$3>($2*.9)' |wc
    151     451    5086
```
