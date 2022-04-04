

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

fasta-splitter.pl --n-parts 20 Proteins2Align.fasta

for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../BuscoFixedChrs.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BuscoFixedChrs.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh
```
