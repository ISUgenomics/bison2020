
# mikado on busco fixed genome


### Realign rnaseq to busco fixed genome
```
/work/gif/remkv6/Olsen/Bison/34_RealignRNA_toRNAPolishWithHisat

for f in ../33_RealignRNA_toRNAPolish/*fastq.gz; do ln -s $f;done

ln -s ../35_FixedBuscosGenomethreader/BuscoFixedChrs.fasta
cp ../../../Toth/04_Annotation/01_Bimpatiens/05_AlignHisat/runPilon.sh .

hisat2-build BuscoFixedChrs.fasta  BuscoFixedChrs

paste <(ls -1 *_1.fastq.gz) <(ls -1 *_2.fastq.gz) |tr "\t" " " |while read line; do echo "sh runPilon.sh BuscoFixedChrs.fasta "$line; done >HisatAlign.sh

 ln -s ../34_RealignRNA_toRNAPolishWithHisat/portcullis_out/3-filt/portcullis_filtered.pass.junctions.bed
```


### run portcullis with new RNAseq alignments
```
/work/gif/remkv6/Olsen/Bison/34_RealignRNA_toRNAPolishWithHisat

ls -1 *sorted.bam |tr "\n" " " |awk '{print $0}'  |while read line; do echo "ml singularity; singularity exec portcullis.img portcullis full -t 36 BuscoFixedChrs.fasta "$line; done >portcullis.sh

```

### Mikado rerun with genomethreader alignments, busco training, and gmap of previous mikado genes (path1)
```
/work/gif/remkv6/Olsen/Bison/37_Mikado_run2
cp ../22_mikado/mammalian.yaml .
cp ../22_mikado/MammalianUniprot.fast* .
cp ../22_mikado/list.txt .
cp ../22_mikado/mikado_0.sub .

ln -s ../35_FixedBuscosGenomethreader/BuscoFixedChrs.fasta

#gmap gff
ln -s ../36_GmapBison/BUSCOFixedChrs.Collapsedmikadoloci.transcripts.gff3

#genomethreader of mikado, ancestral and all 220k uniprot proteins
ln -s ../35_FixedBuscosGenomethreader/Final_GTresults.gff3

busco gffs from below
ln -s ../09_BUSCOComparisons/10_BuscoFixedGenome/BuscoFixedChrseukaryota_odb10/run_eukaryota_odb10/augustus_output/gff/test.gff3  eukaryota.gff3
ln -s ../09_BUSCOComparisons/10_BuscoFixedGenome/BuscoFixedChrsmammalia_odb10/run_mammalia_odb10/augustus_output/gff/mammalia.gff3
ln -s ../09_BUSCOComparisons/10_BuscoFixedGenome/BuscoFixedChrscetartiodactyla_odb10/run_cetartiodactyla_odb10/augustus_output/copy_gff/test.gff3 cetartiodactyla.gff3

#portcullis bed file
 ln -s ../34_RealignRNA_toRNAPolishWithHisat/portcullis_out/3-filt/portcullis_filtered.pass.junctions.bed

#NCBI bison alignment with gmap


```


### Collect busco gff3s
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/10_BuscoFixedGenome/BuscoFixedChrscetartiodactyla_odb10/run_cetartiodactyla_odb10/augustus_output/copy_gff
for f in *gff; do echo "sed -i 's/\"r2/"${f%%.*}"/g' "$f;done >rename.sh
sh rename.sh
for f in *gff; do echo "sed -i 's/\"r2/"${f%%.*}"/g' "$f;done >rename.sh

cat *gff |awk '$3!="protein_match" && $3!="stop_codon" && $3!="start_codon"' >test.gff3

awk '{if ($3=="gene") {print $1,$2,$3,$4,$5,$6,$7,$8,"gene_id","\""$9"\""} else if($3=="transcript") {print $1,$2,$3,$4,$5,$6,$7,$8,"transcript_id","\""$9"\"",";gene_id","\""substr($9,1,length($9)-3)"\""} else {print $0}}' test.gff3 |tr " " "\t" |sed 's/\t/ /9'  |sed 's/\t/ /9'  |sed 's/\t/ /9' >test2.gff3

ml braker; ml augustus
cat test2.gff3|gtf2gff.pl --gff3 --out cetartiodactyla.gff3
cat test2.gff3|gtf2gff.pl --gff3 --out mammalia.gff3
cat test2.gff3|gtf2gff.pl --gff3 --out eukaryota.gff3

/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/10_BuscoFixedGenome/BuscoFixedChrseukaryota_odb10/run_eukaryota_odb10/augustus_output/gff

```

##  Mikado run 2
```
vi PrelimTest.LIST
###############################################################################
cetartiodactyla.gff3  CE  True  1 True  True  True
mammalia.gff3 MA  True  1 True  True  True
eukaryota.gff3  EU  True  1 True  True  True
BUSCOFixedChrs.Collapsedmikadoloci.transcripts.gff3 MI  False   True False
BUSCOFixedChrs.GCF_000754665.1_Bison_UMD1.0_cds_from_genomic.gff3 NI  False   True  True
Final_GTresults.gff3  AL  False   True  True
###############################################################################


# config script for mikado
################################################################################
cd /work/gif/remkv6/Olsen/Bison/37_Mikado_run2
ml miniconda3;source activate mikado


#!/bin/bash
#setup variables
genome="BuscoFixedChrs.fasta"
list="PrelimTest.LIST"
#run splice junction prediction
junctions="portcullis_filtered.pass.junctions.bed"
#configure
mikado configure \
   --list $list \
   --reference $genome \
   --mode permissive \
   --scoring mammalian.yaml \
   --junctions $junctions \
     configuration.yaml
#prepare
mikado prepare \
   --json-conf configuration.yaml
#blast db
source deactivate
ml blast-plus
#makeblastdb \
#   -in MammalianUniprot.fasta \
#   -dbtype prot \
#   -parse_seqids
#blast
blastx \
  -max_target_seqs 5 \
   -num_threads 35 \
   -query mikado_prepared.fasta \
   -outfmt 5 \
   -db MammalianUniprot.fasta \
   -evalue 0.000001 2> blast.log | sed '/^$/d' > mikado.blast.xml
   blastxml=mikado.blast.xml
   #transdecoder
   ml transdecoder
   TransDecoder.LongOrfs \
      -t mikado_prepared.fasta
   TransDecoder.Predict \
      -t mikado_prepared.fasta \
      --cpu 35
   orfs=$(find $(pwd) -name "mikado_prepared.fasta.transdecoder.bed")
   #serialise

   source activate mikado
   mikado serialise \
      --start-method spawn \
      --procs 35 \
      --blast_targets MammalianUniprot.fasta \
      --json-conf configuration.yaml \
      --xml ${blastxml} \
      --orfs ${orfs}
   #pick
   mikado pick \
      --start-method spawn \
      --procs 35 \
      --json-conf configuration.yaml \
      --subloci-out mikado.subloci.gff3


###################################################################################
```


### Find missing Buscos -- from mikado_prepared.fasta
```
mammalia_odb10
C:95.0%[S:7.5%,D:87.5%],F:1.7%,M:3.3%,n:9226
8764    Complete BUSCOs (C)
692     Complete and single-copy BUSCOs (S)
8072    Complete and duplicated BUSCOs (D)
157     Fragmented BUSCOs (F)
305     Missing BUSCOs (M)
9226    Total BUSCO groups searched

eukaryota_odb10 -- 2/3 missing buscos are not found in the cetartiodactyla clade, one is short and may have been culled by mikado
C:98.8%[S:0.8%,D:98.0%],F:0.0%,M:1.2%,n:255
 252     Complete BUSCOs (C)
 2       Complete and single-copy BUSCOs (S)
 250     Complete and duplicated BUSCOs (D)
 0       Fragmented BUSCOs (F)
 3       Missing BUSCOs (M)
 255     Total BUSCO groups searched

 Cetartiodactyla_odb10
 C:93.8%[S:9.7%,D:84.1%],F:1.7%,M:4.5%,n:13335
 12499   Complete BUSCOs (C)
 1289    Complete and single-copy BUSCOs (S)
 11210   Complete and duplicated BUSCOs (D)
 229     Fragmented BUSCOs (F)
 607     Missing BUSCOs (M)
 13335   Total BUSCO groups searched
```
fix the mikado_prepared.gtf so it will mesh with  the other gffs
```
Modify gtf of mikado_prepared.gtf to gff3 and add gene features
ml braker; ml augustus
cat mikado_prepared.gtf |gtf2gff.pl --gff3 --out mikado_prepared.gff3
less mikado_prepared.gff3 |awk '$3=="mRNA"' |sed 's/ID=.*Parent=/ID=/g' |sed 's/\tmRNA\t/\tgene\t/g' |cat - mikado_prepared.gff3 |sort -k1,1V -k4,5nr >GenesAddedmikado_prepared.gff3
gt gff3 -sort -retainids -tidy GenesAddedmikado_prepared.gff3 >ReadyGenesAddedmikado_prepared.gff3
```
cet
```
between direct alignment of buscos, mikado prediction 2 and mikado prepared, how many complete or duplicated buscos do we have?
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated"' |sort -k1,1V -u |wc
  12774  130833 1726774


#getting all of the full copies for cetart
cetart direct alignment -- 5440 genes
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 full_table.tsv) |sort|uniq -c |awk '$1==2 {print $2"\t"substr($2,1,length($2)-3)}' |mikado util grep - ../../../10_BuscoFixedGenome/BuscoFixedChrscetartiodactyla_odb10/run_cetartiodactyla_odb10/augustus_output/gff/cetartiodactyla.gff3 > DirectAlignmentCetMissingBuscos.gff3 &


mikado round 2 finish -- 2671 mRNAs, 2669 genes (2 mRNAs go to the same gene)
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv) |sort|uniq -c |awk '$1==2 {print $2"\t" substr($2,1,length($2)-2)}' |mikado util grep - ../../../../37_Mikado_run2/mikado.loci.gff3 >mikadoRound2FinishMissingBuscos.gff3 &

mikado prepared -- 4662 genes
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv) |sort|uniq -c |awk '$1==2 {print substr($2,1,length($2)-3)"\t" substr($2,1,length($2)-2)"gene"}' |mikado util grep - ../../../../37_Mikado_run2/ReadyGenesAddedmikado_prepared.gff3 >mikadopreparedCetMissingBuscos.gff3 &


#grab those that are fragmented -- direct alignments --
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Fragmented" ' )  |sort -k1,1V -u |awk '$2=="Fragmented" {print $3"\t"substr($3,1,length($3)-3)}' |mikado util grep - ../../../../37_Mikado_run2/cetartiodactyla.gff3 >DirectAlignmentCet_Fragmented.gff3

genes that are fragmented in the round 2 mikado run -- 0
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print $3"\t"substr($3,1,length($3)-2)}' |mikado util grep - ../../../../37_Mikado_run2/mikado.loci.gff3  >MikadoRound2Cet_Fragmented.gff3

mikado prepared that are fragmented -
cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv ../../../12_MikadoRound2/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print substr($3,1,length($3)-3)"\t" substr($3,1,length($3)-2)"gene"}' |mikado util grep - ../../../../37_Mikado_run2/ReadyGenesAddedmikado_prepared.gff3 >MikadopreparedCet_fragmented.gff3

#how many are fragmented?
cat *ragmented.gff3 |awk '$3=="gene"' |wc
144




that would leave me with 12774 complete and duplicated, 144 fragmented, and 78 missing for cet clade

These cet buscos are ready to merge
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/14_DirectAlignmentsOfBusco/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10
 "DirectAlignmentCetMissingBuscos.gff3 mikadoRound2FinishMissingBuscos.gff3 mikadopreparedCetMissingBuscos.gff3 DirectAlignmentCet_Fragmented.gff3 MikadoRound2Cet_Fragmented.gff3 MikadopreparedCet_fragmented.gff3"
```

Mammalia
```
305 missing buscos


/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/14_DirectAlignmentsOfBusco/mammalia_Proteins.Busco/run_mammalia_odb10
mammalia direct alignment complete and duplicated -- 3808
cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv | awk '$2=="Complete" || $2=="Duplicated"' | sort -k4,4Vr | sort -k1,1V -u | cut -f 3 | cat - <(cut -f 3 full_table.tsv) | sort | uniq -c | awk '$1==2 {print $2"\t"substr($2,1,length($2)-3)}' | mikado util grep - ../../../10_BuscoFixedGenome/BuscoFixedChrsmammalia_odb10/run_mammalia_odb10/augustus_output/gff/mammalia.gff3 > DirectAlignmentMammaliaMissingBuscos.gff3


Round 2 mikado -- 1623
cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv) |sort|uniq -c |awk '$1==2 {print $2"\t" substr($2,1,length($2)-2)}' |mikado util grep - ../../../../37_Mikado_run2/mikado.loci.gff3 >mikadoRound2FinishMissingBuscos.gff3 &

Mikado round2 prepared 3479
cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv) |sort|uniq -c |awk '$1==2 {print substr($2,1,length($2)-3)"\t" substr($2,1,length($2)-2)"gene"}' |mikado util grep - ../../../../37_Mikado_run2/ReadyGenesAddedmikado_prepared.gff3 >mikadopreparedMammaliaMissingBuscos.gff3 &



FRAGMENTED -- 100 total
#grab those that are fragmented -- direct alignments  -- 56
cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print $3"\t"substr($3,1,length($3)-3)}' |mikado util grep - ../../../10_BuscoFixedGenome/BuscoFixedChrsmammalia_odb10/run_mammalia_odb10/augustus_output/gff/mammalia.gff3 >DirectAlignmentMammalia_Fragmented.gff3

genes that are fragmented in the round 2 mikado run -- 1
cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat -  <(cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print $3"\t"substr($3,1,length($3)-2)}' |mikado util grep - ../../../../37_Mikado_run2/mikado.loci.gff3 |awk '$3!="superlocus"' |awk 'substr($1,1,1)!="#"' >MikadoRound2Mammalia_Fragmented.gff3

mikado prepared that are fragmented - 43
cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat -  <(cat full_table.tsv ../../../13_MikadoPreparedRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv ../../../12_MikadoRound2/mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2=="Fragmented" ' )  |sort -k1,1V -u |awk '$2=="Fragmented" {print substr($3,1,length($3)-3)"\t" substr($3,1,length($3)-2)"gene"}' |mikado util grep - ../../../../37_Mikado_run2/ReadyGenesAddedmikado_prepared.gff3 >MikadopreparedMammalia_fragmented.gff3


So I have 100 fragmented, 8,911 complete and/or duplicated

```

Eukaryota
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/14_DirectAlignmentsOfBusco/eukaryota_Proteins.Busco/run_eukaryota_odb10

eukaryota direct alignment complete and duplicated --82 genes
cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv | awk '$2=="Complete" || $2=="Duplicated"' | sort -k4,4Vr | sort -k1,1V -u | cut -f 3 | cat - <(cut -f 3 full_table.tsv) | sort | uniq -c | awk '$1==2 {print $2"\t"substr($2,1,length($2)-3)}' | mikado util grep - ../../../../37_Mikado_run2/eukaryota.gff3 > DirectAlignmentEukaryotaMissingBuscos.gff3


Round 2 mikado -- 140 genes
cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv  |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv) |sort|uniq -c |awk '$1==2 {print $2"\t" substr($2,1,length($2)-2)}' |mikado util grep - ../../../../37_Mikado_run2/mikado.loci.gff3 >mikadoRound2FinishEukMissingBuscos.gff3 &


Mikado round2 prepared -- 31 genes
cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv  |awk '$2=="Complete" || $2=="Duplicated"' |sort -k4,4Vr |sort -k1,1V -u |cut -f 3 |cat - <(cut -f 3 ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv) |sort|uniq -c |awk '$1==2 {print substr($2,1,length($2)-3)"\t" substr($2,1,length($2)-2)"gene"}' |mikado util grep - ../../../../37_Mikado_run2/ReadyGenesAddedmikado_prepared.gff3 >mikadopreparedEukaryotaMissingBuscos.gff3 &




FRAGMENTED -- potentially 2 genes, but likely none due to alignment of these three genes to ncbi NR delimited to the cetartydactlia clade.  Not even in bos taurus.
#grab those that are fragmented -- direct alignments  -- 0
cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv  |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat  - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print $3"\t"substr($3,1,length($3)-3)}' |mikado util grep - ../../../../37_Mikado_run2/eukaryota.gff3 >DirectAlignmentEukaryota_Fragmented.gff3

genes that are fragmented in the round 2 mikado run -- 0
cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv  |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat  - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print $3"\t"substr($3,1,length($3)-2)}' |mikado util grep - ../../../../37_Mikado_run2/mikado.loci.gff3 |awk '$3!="superlocus"' |awk 'substr($1,1,1)!="#"' >MikadoRound2Eukaryota_Fragmented.gff3

mikado prepared that are fragmented - 0
cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv  |awk '$2=="Complete" || $2=="Duplicated" {print $1}' |cat  - <(cat full_table.tsv ../../../13_MikadoPreparedRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv ../../../12_MikadoRound2/eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv |awk '$2=="Fragmented" ' ) |sort -k1,1V -u |awk '$2=="Fragmented" {print substr($2,1,length($2)-3)"\t" substr($2,1,length($2)-2)"gene"}' |mikado util grep - ../../../../37_Mikado_run2/ReadyGenesAddedmikado_prepared.gff3 >MikadopreparedEukyarota_fragmented.gff3
```


Concatenate the buscos and create proper gff3
```
cat  cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/*gff3 mammalia_Proteins.Busco/run_mammalia_odb10/*gff3 eukaryota_Proteins.Busco/run_eukaryota_odb10/*gff3  |awk '$3!="intron" && $3!="transcription_start_site" && $3!="transcription_end_site"' |awk 'substr($1,1,1)!="#"' >PreliminaryUnsortedBuscos.gff3
gt gff3  -force -sort -tidy -o AllBuscos.gff3 PreliminaryUnsortedBuscos.gff3
```

grab the rest of the genes
```
bedtools intersect -v -wo -b <(awk '$3=="mRNA"' AllBuscos.gff3) -a <(awk '$3=="mRNA"' ../../37_Mikado_run2/mikado.loci.gff3)  |sed 's/;/\t/g' |sed 's/ID=//g' |sed 's/\.CDS/\t/g' |awk '{print $9"\t"substr($11,1,length($11)-2)}' |sort|uniq|sed 's/Name=//g' |mikado util grep - ../../37_Mikado_run2/mikado.loci.gff3 >RemainingNONbuscogenes.gff3
```
 combine and format
 ```
 cat AllBuscos.gff3 RemainingNONbuscogenes.gff3 |awk 'substr($1,1,1)!="#"' |sort -k1,1V -k4,5n >ConcatenatedBuscoAndNonBusco.gff3
gt gff3  -force -sort -tidy -o TidyConcatenatedBuscoAndNonBusco.gff3 ConcatenatedBuscoAndNonBusco.gff3
 ```
calling some of these duplicate
 extract proteins
