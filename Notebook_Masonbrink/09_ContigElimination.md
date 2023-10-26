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

echo "cut -f 1,7,8  Queries4Round3.part*.blastout |uniq|awk '{if(\$2>\$3){print \$1, \$3, \$2} else if(\$3>\$2) {print \$1,\$2, \$3}}' |tr \" \" \"\t\" |sort -k 1,1V -k2,3n |bedtools merge -d 100 -i - >mergedRound3BlastsFinished.bed" >merger3.sh

#Round 3 didnt complete, extract those that are missing
ls -lrth *blast3_*.e* |awk '$5!=0' |awk '{print $9}' |sed 's/\..*/./g' |sed 's/$/sub/g' |while read line; do tail -n 2 $line; done |awk '{print $15}' |sed 's/  / /g'| tr "\n" " " |sed 's/^/cat /g' |sed 's/blastout/fasta/g' |sed 's/$/ >Q3Unfinished.fasta/g' |less

cat Queries4Round3.part-44.fasta  Queries4Round3.part-49.fasta  Queries4Round3.part-18.fasta  Queries4Round3.part-13.fasta  Queries4Round3.part-19.fasta  Queries4Round3.part-28.fasta  Queries4Round3.part-30.fasta  Queries4Round3.part-03.fasta  Queries4Round3.part-36.fasta  Queries4Round3.part-41.fasta  Queries4Round3.part-42.fasta  Queries4Round3.part-51.fasta  Queries4Round3.part-52.fasta  Queries4Round3.part-55.fasta  Queries4Round3.part-56.fasta  Queries4Round3.part-58.fasta  Queries4Round3.part-61.fasta  Queries4Round3.part-62.fasta  Queries4Round3.part-68.fasta  Queries4Round3.part-67.fasta  Queries4Round3.part-70.fasta  Queries4Round3.part-07.fasta  Queries4Round3.part-71.fasta  Queries4Round3.part-73.fasta  Queries4Round3.part-74.fasta  Queries4Round3.part-77.fasta  Queries4Round3.part-80.fasta  Queries4Round3.part-84.fasta  Queries4Round3.part-88.fasta  Queries4Round3.part-90.fasta  Queries4Round3.part-92.fasta  Queries4Round3.part-98.fasta   >Q3Unfinished.fasta

cdbfasta Q3Unfinished.fasta

cat Queries4Round3.part-44.blastout  Queries4Round3.part-49.blastout  Queries4Round3.part-18.blastout  Queries4Round3.part-13.blastout  Queries4Round3.part-19.blastout  Queries4Round3.part-28.blastout  Queries4Round3.part-30.blastout  Queries4Round3.part-03.blastout  Queries4Round3.part-36.blastout  Queries4Round3.part-41.blastout  Queries4Round3.part-42.blastout  Queries4Round3.part-51.blastout  Queries4Round3.part-52.blastout  Queries4Round3.part-55.blastout  Queries4Round3.part-56.blastout  Queries4Round3.part-58.blastout  Queries4Round3.part-61.blastout  Queries4Round3.part-62.blastout  Queries4Round3.part-68.blastout  Queries4Round3.part-67.blastout  Queries4Round3.part-70.blastout  Queries4Round3.part-07.blastout  Queries4Round3.part-71.blastout  Queries4Round3.part-73.blastout  Queries4Round3.part-74.blastout  Queries4Round3.part-77.blastout  Queries4Round3.part-80.blastout  Queries4Round3.part-84.blastout  Queries4Round3.part-88.blastout  Queries4Round3.part-90.blastout  Queries4Round3.part-92.blastout  Queries4Round3.part-98.blastout   |awk '{print $1} ' |sort|uniq|grep -v -w -f - <(grep ">" Q3Unfinished.fasta |sed 's/>//g' ) |cdbyank Q3Unfinished.fasta.cidx >Query4.fasta

#runMinimap.sh
##############################################################################
#!/bin/bash
query=$1
target=$2
outname="${query%.*}_${target%.*}_minimap2.paf"
module load minimap2
minimap2 -x asm5 -t 36 $target $query > ${outname}
##############################################################################

### testing
less Query4_BigContigs_minimap2.paf |awk '{print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 100 -i - >LittleContigRedundancy100.bed
less LittleContigRedundancy100.bed |cut -f 1 |while read line; do grep $line LittleContigs.length >>LittleContigRedundancy100.lengths;done
paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4)' |less

#How many contigs are greater than 90% mapping? (7 possible)  This is only feasible for small contigs
paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4<3000' |wc
      2       8      78

less Query4_BigContigs_minimap2.paf |awk '{print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 1000 -i - >LittleContigRedundancy1000.bed
less LittleContigRedundancy1000.bed |cut -f 1 |while read line; do grep $line LittleContigs.length >>LittleContigRedundancy1000.lengths;done

paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4)' |cut -f 1 |sort |uniq|less
#How many contigs are greater than 90% repeat in 3kb above merging 1000bp gaps? (37  total)
paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4>2999' |awk '{print $1}' |sort|uniq|wc
          20      20     518

 bioawk -c fastx '{print $name,length($seq)}'  Query4.fasta >Query4.lengths

### testing




4kb, because some of the large scaffolds had few interstitial 1-4 kb gaps once and awhile.
less Query4_BigContigs_minimap2.paf |awk '{print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 4000 -i - |wc
     43     129    1554
   less Query4_BigContigs_minimap2.paf |awk '{print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 4000 -i - >mergedRound4MinimapFinished.bed

Finished little to big,  2,655 contigs eliminated, 255 littles and 31 pseudomolecules.

 cat merged* |sort -k1,1V -k2,3n |bedtools merge -d 1000 -i - >AllmergedLittleContigs2Removebed

 less AllmergedLittleContigs2Removebed |awk '{print $1}' |while read line; do grep "$line" LittleContigs.length >>AllmergedLittleContigs2Removebed.lengths;do ne

#scan for manual removal splits gaps wider than 1kb in large contigs.  How many remain?
 paste AllmergedLittleContigs2Removebed AllmergedLittleContigs2Removebed.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4)' |less

 paste AllmergedLittleContigs2Removebed AllmergedLittleContigs2Removebed.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4) && $4>3000' >RemainingContigsNotRedundant.bed

#add comparison to repeats, only two contigs removed in this way.
 cat RemainingContigsNotRedundant.bed ../10_RepeatModelerMasker/AllLittleContigs/ContigsNot90%Repeat.bed |sort -k1,1V -k2,3n |awk '{print $1,$2,$3}' |tr " " "\t" |bedtools merge -d 100 -i - >NonredundantContigsMergedWithRepeats.bed
 contig_2321__unscaffolded
 contig_2602__unscaffolded

less RemainingContigsNotRedundant.bed |awk '{print $1}' |grep  -v -f - LittleContigs.length >RemainingLittleContigs.length
  awk '{print $1}' RemainingLittleContigs.length |cdbyank LittleContigs.fasta.cidx  >RemainingLittleContigs.fasta

#summary of what remains that is not redundant with the genome
awk '{print $2}' RemainingLittleContigs.length |summary.sh
Total:  97,734
Count:  7
Mean:   13,962
Median: 11,004
Min:    6,269
Max:    27,470

  [remkv6@nova024 07_ContigPurge]$ awk '{print $2}' LittleContigs.length |summary.sh
  Total:  123,901,923
  Count:  2,910
  Mean:   42,577
  Median: 4,967
  Min:    248
  Max:    909,724


Looks like there were 2,903 scaffolds eliminated this way. 

```
### Contigs that are repeats
```
/work/gif/remkv6/Olsen/Bison/10_RepeatModelerMasker/AllLittleContigs

 bioawk -c fastx '{print $name, length($seq)}' ../LittleContigs.fasta >LittleContigs.length

#if I merge the gaps in the alignment of repeats that are 100bp or smaller
less LittleContigs.fasta.out.gff |awk '{if($5>$4) {print $1,$4,$5} else {print $1,$5,$4}}' |sort -k1,1V -k2,3n |tr " " "\t" |bedtools merge -d 100 -i - >LittleContigRedundancy100.bed
less LittleContigRedundancy100.bed |cut -f 1 |while read line; do grep $line LittleContigs.length >>LittleContigRedundancy100.lengths;done
paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4)' |less

#How many contigs are greater than 90% repeat? (1065 possible)  This is only feasible for small contigs
paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4<3000' |wc
    931    3724   35004



less LittleContigs.fasta.out.gff |awk '{if($5>$4) {print $1,$4,$5} else {print $1,$5,$4}}' |sort -k1,1V -k2,3n |tr " " "\t" |bedtools merge -d 1000 -i - >LittleContigRedundancy1000.bed
less LittleContigRedundancy1000.bed |cut -f 1 |while read line; do grep $line LittleContigs.length >>LittleContigRedundancy1000.lengths;done

paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4)' |cut -f 1 |sort |uniq|less

#How many contigs are greater than 90% repeat in 3kb above merging 1000bp gaps? (1845  total)
paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4>3000' |wc
   1736    6944   69039



#Combine both above to see contigs that are greater than 90% repetitive sequences
cat <(paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4<3000') <(paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4>3000') |awk '{print $1}' |sort|uniq|wc
      2667    2667   69551

#This is a list of contigs that can safely be removed with very little impact on the genome.
cat <(paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4<3000') <(paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)>(.9*$4) && $4>3000') |awk '{print $1}' |sort|uniq >Repetitive90Scaffold.list

cat <(paste LittleContigRedundancy100.bed LittleContigRedundancy100.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4) && $4<3000') <(paste LittleContigRedundancy1000.bed LittleContigRedundancy1000.lengths |awk '{print $1,$2,$3,$5}' |awk '($3-$2)<(.9*$4) && $4>3000') >ContigsNot90%Repeat.bed

cat RemainingLittleContigs.fasta BigContigs.fasta  >Ready2PolishBisonBison.fasta
```
### Contigs that are contaminants
