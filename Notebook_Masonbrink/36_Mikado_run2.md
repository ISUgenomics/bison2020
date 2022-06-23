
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
for f in *gff; do echo "sed -i 's/r2\.m1\./"${f%%.*}"/g' "$f;done >rename.sh
sh rename.sh
cat *gff |awk '$3!="protein_match" && $3!="stop_codon" && $3!="start_codon"' >test.gff3

awk '{if ($3=="gene") {print $1,$2,$3,$4,$5,$6,$7,$8,"gene_id","\""$9"\""} else if($3=="transcript") {print $1,$2,$3,$4,$5,$6,$7,$8,"transcript_id","\""$9"\"",";gene_id","\""substr($9,1,length($9)-3)"\""} else {print $0}}' test.gff3 |tr " " "\t" |sed 's/\t/ /9'  |sed 's/\t/ /9'  |sed 's/\t/ /9' >test2.gff3

ml braker; ml augustus
cat test2.gff3|gtf2gff.pl --gff3 --out mammalia.gff3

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
