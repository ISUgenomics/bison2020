

Get complete BUSCOs from previous BUSCO runs
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/09_MikadoProteinPrediction

#total of cetertiodactyla from multiple runs of busco on different genome versions
How many Missing buscos can I fix
less cetartiodactylaMissing.fasta |grep ">" |sed 's/>//g' |grep -w -f - <
(cat ../06_PilonPolishLong2/BisonbisonGenomeLong2/run_cetartiodactyla_odb10/full_table.tsv ../08_PolishedBisonGenomeLong1HiC2Pilon/BisonbisonGenomeLong1HIC1/run_cetartiodactyla_odb10/full_table.tsv ../04_PilonPolishing/BisonbisonGenome/run_cetartiodactyla_odb10/full_table.tsv ../03_PhaseAndMeAssembly2/PGA_assembly2Busco/run_cetartiodactyla_odb10/full_table.tsv) |awk '$2=="Complete"' |sort -u -k1,1V|wc
   776   10127  117605


#Get those complete from the HIC polished genome
less cetartiodactylaMissing.fasta |grep ">" |sed 's/>//g' |grep -w -f - ../08_PolishedBisonGenomeLong1HiC2Pilon/BisonbisonGenomeLong1HIC1/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $3,$4,$5}' |tr " " "\t" |bedtools getfasta -fi ../08_PolishedBisonGenomeLong1HiC2Pilon/HICPolishBisonbisonGenome.fasta -fo MissingCet08.fasta -bed -

#get rid of the complete ones I already extracted, i.e. subtract from the list
less cetartiodactylaMissing.fasta |grep ">" |sed 's/>//g' |grep -w -f - ../08_PolishedBisonGenomeLong1HiC2Pilon/BisonbisonGenomeLong1HIC1/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $1}' |grep -v -w -f - <(less cetartiodactylaMissing.fasta |grep ">" |sed 's/>//g' ) >CetMissing2.list


#get those complete from the second round of nanopore polishing
grep -w -f CetMissing2.list ../06_PilonPolishLong2/BisonbisonGenomeLong2/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $3,$4,$5}' |tr " " "\t" |bedtools getfasta -fi ../06_PilonPolishLong2/LongRead2PolishedBisonGenome.fasta -fo MissingCet06.fasta -bed -

#again get rid of the complete ones I already extracted, i.e. subtract from list
grep -w -f CetMissing2.list ../06_PilonPolishLong2/BisonbisonGenomeLong2/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $1}' |grep -w -v -f - CetMissing2.list >CetMissing3.list

#get those complete from the first round of nanopore polishing
grep -w -f CetMissing3.list ../04_PilonPolishing/BisonbisonGenome/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $3,$4,$5}' |tr " " "\t" |bedtools getfasta -fi ../04_PilonPolishing/BisonbisonGenome.fasta -fo MissingCet04.fasta -bed -
#get rid of the complete ones I already extracted. i.e. subract from the list
grep -w -f CetMissing3.list ../04_PilonPolishing/BisonbisonGenome/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $1}' |grep -w -v -f - CetMissing3.list >CetMissing4.list

#get those complete from the phase genomics second assembly.
grep -w -f CetMissing4.list ../03_PhaseAndMeAssembly2/PGA_assembly2Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete"' |awk '{print $3,$4,$5}' |tr " " "\t" |bedtools getfasta -fi ../03_PhaseAndMeAssembly2/PGA_assembly.fasta -fo MissingCet03.fasta -bed -

#do I have them all?
cat MissingCet08.fasta MissingCet06.fasta MissingCet04.fasta MissingCet03.fasta |grep -c ">"
776
yes.

#grab the two missing eukaryota genes that were complete in other assembiles -- hic polished assembly
less eukaryotaMissing.fasta |grep ">" |sed 's/>//g' |grep -f - ../08_PolishedBisonGenomeLong1HiC2Pilon/BisonbisonGenomeLong1HIC1/run_eukaryota_odb10/full_table.tsv|awk '$2=="Complete"' |awk '{print $3,$4,$5}' |tr " " "\t" |bedtools getfasta -fi ../08_PolishedBisonGenomeLong1HiC2Pilon/HICPolishBisonbisonGenome.fasta -fo MissingEuk08.fasta -bed -

#add eukaryota missing, do I have them all
cat MissingCet08.fasta MissingCet06.fasta MissingCet04.fasta MissingCet03.fasta MissingEuk08.fasta |grep -c ">"
778
yes.
```


Map extracted busco region sequences with Minimap
```

cp /work/gif/remkv6/Salas-Fernandez/18_REF_Assembly1/runMinimap.sh .
cat MissingCet08.fasta MissingCet06.fasta MissingCet04.fasta MissingCet03.fasta MissingEuk08.fasta >Missing2fix.fasta

sh runMinimap.sh Missing2fix.fasta FixedRNAPolishedBisonGenome.fasta
#runMinimap.sh
##############################################################################
#!/bin/bash
query=$1
target=$2
outname="${query%.*}_${target%.*}_minimap2.paf"
module load minimap2
minimap2 -x asm5 -t 36 $target $query > ${outname}
##############################################################################

#gets the positions in the new genome in the fasta header in tab format.  removed duplicates by heand from mapping prior to this.
#extracts the genomic positions of missing buscos
less Missing2fix_FixedRNAPolishedBisonGenome_minimap2.paf |awk '{print $1}' |cdbyank Missing2fix.fasta.cidx |tr "\n" "\t" |sed 's/>/\n>/g' |awk 'NR>1' |paste <(cut -f 6,8,9 Missing2fix_FixedRNAPolishedBisonGenome_minimap2.paf ) - >ExtractedSequencesWithPositions


#gets the complementary sequences that are not in the extracted busco regions
less ExtractedSequencesWithPositions |cut -f 1,2,3|sort -k1,1V -k2,3n |bedtools complement -i - -g chrom.sizes  |bedtools getfasta -fi FixedRNAPolishedBisonGenome.fasta -fo Complements.tab -bed - -tab

#mix and sort the extracted busco ranges and the complement sequence intervals
less Complements.tab |sed 's/\:/\t/g' |sed 's/\-/\t/g' |cat - ExtractedSequencesWithPositions |sort -k1,1V -k2,3n >StackedFixedChrSegments.tab

#separate chromosomes
less Chr.list|while read line; do grep $line StackedFixedChrSegments.tab >${line}.OrderedSegements.tab;done

#convert to fasta from tab and name
for f in *Segements.tab; do echo "cut -f 4 "$f"|tr \"\n\" \" \" |sed 's/ //g' |awk '{print\">"${f%.OrderedSegements.tab*}"\";print \$0}' >"${f%.OrderedSegements.tab*}".fasta";done >convert2fasta.sh
sh convert2fasta.sh

#concatenate fasta files to make genome
cat *pilon.fasta >BuscoFixedChrs.fasta
```

### Run genomethreader on ancestral proteins and mikado loci
```
/work/gif/remkv6/Olsen/Bison/35_FixedBuscosGenomethreader
ln -s ../09_BUSCOComparisons/09_MikadoProteinPrediction/BuscoFixedChrs.fasta
cat ../22_mikado/Collapsedmikadoloci.proteins.fasta ../09_BUSCOComparisons/09_MikadoProteinPrediction/busco_downloads/lineages/*/ancestral >Proteins2Align.fasta

#remove period stop codons
sed -i  '/^[^>]/s/\.//g'  Proteins2Align.fasta
#add stop codons
gt seqtransform -addstopaminos Proteins2Align.fasta >Proteins2AlignAddStop.fasta
#rename
awk '/^>/{print ">" ++i; next}{print}' <Proteins2AlignAddStop.fasta >Proteins2AlignAddStopRenamed.fasta

fasta-splitter.pl --n-parts 900 Proteins2AlignAddStopRenamed.fasta

for f in *part*fasta; do echo "ml purge;mkdir "$f"dir; cd "$f"dir; ln -s ../BuscoFixedChrs.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BuscoFixedChrs.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh
```

Only 7 of the 20 jobs were able to finish.   Concatenating and splitting again into much smaller files
```
ls -lrth */*aln |awk '$5==0' |sed 's/aln/.fasta/g' |awk '{print $9}' |tr "\n" " " |awk '{print $0}' |sed 's/^/cat /g' |sed 's/$/ >RemainingProteins.fasta/g' >GetRemainingProteins.sh
sh GetRemainingProteins.sh
grep -c ">" RemainingProteins.fasta
47654


fasta-splitter.pl --n-parts 99 RemainingProteinsRenamed.fasta

for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../BuscoFixedChrs.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BuscoFixedChrs.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout -v";done  >gth.sh

```

### Concatenate gt gff3 output with genometools
```
/work/gif/remkv6/Olsen/Bison/35_FixedBuscosGenomethreader
gt gff3 -tidy -sort -fixregionboundaries */*aln  >ConcatGenomethreaderSort.gff3
gt gff3 -tidy -sort -fixregionboundaries */*aln  >ConcatGenomethreaderSort2.gff3
gt gff3 -tidy -sort -fixregionboundaries ConcatG*  >Run1GenomethreaderSort.gff3
```
Reextract proteins that are remaining
```
grep ">" Proteins2AlignAddStopRenamed.fasta |sed 's/>//g' >Proteins2AlignAddStopRenamed.list
cdbfasta Proteins2AlignAddStopRenamed.fasta

less Run1GenomethreaderSort.gff3 |awk '$3=="mRNA"' |sed 's/;/\t/2' |cut -f 10 |awk '{print $1}' |sort|uniq|sed 's/Target=//g' |cat - Proteins2AlignAddStopRenamed.list |sort |uniq -c |awk '$1==1{print $2}' |cdbyank Proteins2AlignAddStopRenamed.fasta |sed 's/\*//g' >RemainingProteins2AlignAddStopRenamed.fasta


#The hanging doesnt appear to be a flaw in either sequence set, though one is folded and the other not.   to see if sequence folding is the issue-- multiline vs single line
Multi column could be an issue, but unlikely may try...
#less Proteins2AlignAddStop.fasta |awk '{print $1}' >OneColProteins2AlignAddStop.fasta
#Going to try splitting into smaller files to locate the issue


fasta-splitter.pl --n-parts 6000  Proteins2AlignAddStop.fasta

for f in *part*fasta; do echo "ml purge;mkdir "$f"dir; cd "$f"dir; ln -s ../BuscoFixedChrs.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BuscoFixedChrs.fasta -protein "$f" -gff3out -o "${f%.*}"aln -v -force -intermediate";done  >gth.sh
```

### These ran, but some ran for days. Made the genome uppercase to see if that is what is making the alignments go so slow

```
gt gff3 -tidy -sort -fixregionboundaries */*aln Run1GenomethreaderSort.gff3  >Run2GenomethreaderSort.gff3

less Run2GenomethreaderSort.gff3 |awk '$3=="mRNA"' |sed 's/;/\t/2' |cut -f 10 |awk '{print $1}' |sort|uniq|sed 's/Target=//g' |cat - Proteins2AlignAddStopRenamed.list |sort |uniq -c |awk '$1==1{print $2}' |cdbyank Proteins2AlignAddStopRenamed.fasta |sed 's/\*//g' >RemainingProteins3AlignAddStopRenamed.fasta

#still like 60k proteins to align
fasta-splitter.pl --n-parts 400  RemainingProteins3AlignAddStopRenamed.fasta
fasta-splitter.pl --n-parts 2 UppercaseBuscoFixedChrs.fasta

#splitting the reference, cause God this is taking forever
mv  UppercaseBuscoFixedChrs.part-1.fasta UppercaseBuscoFixedChrs_FirstHalf.fasta
mv UppercaseBuscoFixedChrs.part-2.fasta UppercaseBuscoFixedChrs_SecondHalf.fasta

for f in *part*fasta; do echo "ml purge;mkdir "$f"dir; cd "$f"dir; ln -s ../UppercaseBuscoFixedChrs_FirstHalf.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic UppercaseBuscoFixedChrs_FirstHalf.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >>gth.sh
for f in *part*fasta; do echo "ml purge;mkdir "$f"dir; cd "$f"dir; ln -s ../UppercaseBuscoFixedChrs_SecondHalf.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic UppercaseBuscoFixedChrs_SecondHalf.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >>gth.sh

# 322 of these jobs finished, 78 did not. there were 800 jobs total and they were overwritten by the second half alignments.  
This is becoming ludicrous on time constriants.  Switching method to gmap for the mikado transcripts, busco does their own prediction, so will merge gff3 of buscos, with this gff3 and the gmap alignment of mikado transcripts to make the  final annotation in mikado.

```
Final result
```
gt gff3 -tidy -sort -fixregionboundaries */*aln *gff3 >Final_GTresults.gff3

awk '$3=="gene"' Final_GTresults.gff3 |wc
 319311 3026895 23808704
```
