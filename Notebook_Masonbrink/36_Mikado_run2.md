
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




### Retry by merging all gffs and extractin the proteins, running busco and then selecting all complete
```
#combine all the gffs that went into mikado round 2
gt gff3 -force -tidy -sort -o test.gff3 <(awk 'substr($1,1,1)!="#"' BUSCOFixedChrs.Collapsedmikadoloci.transcripts.gff3 BUSCOFixedChrs.GCF_000754665.1_Bison_UMD1.0_cds_from_genomic.gff3 cetartiodactyla.gff3 eukaryota.gff3 mammalia.gff3 Final_GTresults.gff3 mikado.loci.gff3 )
gffread -g BuscoFixedChrs.fasta test.gff3 -y test.proteins.gff3

# create a database of mrna to gene names
awk '$3=="mRNA"' test.gff3 |cut -f 9 |sed 's/;/\t/g' |cut -f 1,2 |sed 's/ID=//g' |sed 's/Parent=//g' >test_mrna_to_gene.list

#create busco lists
less mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk 'substr($1,1,1)!="#"' |sort -k1,1 -u |awk '$2!="Missing"' |awk '{print $3"\t"}' |grep -f - test_mrna_to_gene.list  >MammalianBuscos.list
less eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv |awk 'substr($1,1,1)!="#"' |sort -k1,1 -u |awk '$2!="Missing"' |awk '{print $3"\t"}' |grep -f - test_mrna_to_gene.list >EukaryotaBuscos.list
less cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv awk 'substr($1,1,1)!="#"' |sort -k1,1 -u |awk '$2!="Missing"' |awk '{print $3"\t"}' |grep -f - test_mrna_to_gene.list >CetBuscos.list

#get the remaining genes that are non-busco
cat eukaryota_Proteins.Busco/run_eukaryota_odb10/full_table.tsv cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10/full_table.tsv mammalia_Proteins.Busco/run_mammalia_odb10/full_table.tsv |awk '$2!="Missing" && substr($1,1,1)!="#"' |awk '{print $3}'  |sort|uniq|cat - <(cut -f 1 test_mrna_to_gene.list ) |sort|uniq -c |awk '$1!=1' |awk '{print $2"\t"}' |cat - test_mrna_to_gene.list |sort -k1,1 -u |awk 'NF==2' >AllNonBuscos.list

#extract from gff3
mikado util grep AllNonBuscos.list test.gff3 >AllNonBuscos.gff3

#collapse the gene models that remain and have identical or shorter introns, remove all modesl that do not produce a proper protein
gffread -C -M -K -Q -V -g BuscoFixedChrs.fasta AllNonBuscos.gff3 -o CollapsedAlNonBuscos.gff3

# get all the busco genes together
cat CetBuscos.list EukaryotaBuscos.list MammalianBuscos.list |sort|uniq|mikado util grep - test.gff3 >CombinedBuscos.gff3
```

### Mikado rerun with select proteins/alignments
```

-- these are not in the correct order, instructions on the mikado tutorial website are incorrect.  Made manual modifications in the config file.   
vi Rnd3PrelimTest.LIST
##########################
CollapsedAlNonBuscos.gff3       CE      True    1       True    True    True
CombinedBuscos.gff3     MA      True    30      True    True    True
##############################

cd /work/gif/remkv6/Olsen/Bison/37_Mikado_run2
ml purge;ml miniconda3;source activate mikado


#!/bin/bash
#setup variables
genome="BuscoFixedChrs.fasta"
list="Rnd3PrelimTest.LIST"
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
#source deactivate
ml blast-plus
#makeblastdb \
#   -in MammalianUniprot.fasta \
#   -dbtype prot \
#   -parse_seqids
#blast I split the mikado_prepared.fasta and combined
#blastx \
#  -max_target_seqs 5 \

#   -num_threads 35 \
#   -query mikado_prepared.fasta \
#   -outfmt 5 \
#   -db MammalianUniprot.fasta \
#   -evalue 0.000001 2> blast.log | sed '/^$/d' > mikado.blast.xml
   blastxml=AllBlasts.xml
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
   #pick -- does not work without the debug
   mikado pick \
      --start-method spawn \
      --procs 35 \
      --json-conf configuration.yaml \
      --subloci-out mikado.subloci.gff3
      --lv DEBUG

```
Mikado rnd3 blast
```
/work/gif/remkv6/Olsen/Bison/37_Mikado_run2/01_blastSplit
~/common_scripts/fasta-splitter.pl --n-parts  99 ../mikado_prepared.fasta

for f in *fasta; do echo "ml blast-plus; blastx -max_target_seqs 10 -num_threads 3 -query "$f" -outfmt 5 -db ../MammalianUniprot.fasta -evalue 0.000001 -out "${f%.*}".blastout";done >blast.sh

merge the split blasts
python2 ./BlastXMLmerge.py test.xml  mikado_prepared.part-01.blastout mikado_prepared.part-02.blastout mikado_prepared.part-03.blastout mikado_prepared.part-04.blastout mikado_prepared.part-05.blastout mikado_prepared.part-06.blastout mikado_prepared.part-07.blastout mikado_prepared.part-08.blastout mikado_prepared.part-09.blastout mikado_prepared.part-10.blastout mikado_prepared.part-11.blastout mikado_prepared.part-12.blastout mikado_prepared.part-13.blastout mikado_prepared.part-14.blastout mikado_prepared.part-15.blastout mikado_prepared.part-16.blastout mikado_prepared.part-17.blastout mikado_prepared.part-18.blastout mikado_prepared.part-19.blastout mikado_prepared.part-20.blastout mikado_prepared.part-21.blastout mikado_prepared.part-22.blastout mikado_prepared.part-23.blastout mikado_prepared.part-24.blastout mikado_prepared.part-25.blastout mikado_prepared.part-26.blastout mikado_prepared.part-27.blastout mikado_prepared.part-28.blastout mikado_prepared.part-29.blastout mikado_prepared.part-30.blastout mikado_prepared.part-31.blastout mikado_prepared.part-32.blastout mikado_prepared.part-33.blastout mikado_prepared.part-34.blastout mikado_prepared.part-35.blastout mikado_prepared.part-36.blastout mikado_prepared.part-37.blastout mikado_prepared.part-38.blastout mikado_prepared.part-39.blastout mikado_prepared.part-40.blastout mikado_prepared.part-41.blastout mikado_prepared.part-42.blastout mikado_prepared.part-43.blastout mikado_prepared.part-44.blastout mikado_prepared.part-45.blastout mikado_prepared.part-46.blastout mikado_prepared.part-47.blastout mikado_prepared.part-48.blastout mikado_prepared.part-49.blastout mikado_prepared.part-50.blastout mikado_prepared.part-51.blastout mikado_prepared.part-52.blastout mikado_prepared.part-53.blastout mikado_prepared.part-54.blastout mikado_prepared.part-55.blastout mikado_prepared.part-56.blastout mikado_prepared.part-57.blastout mikado_prepared.part-58.blastout mikado_prepared.part-59.blastout mikado_prepared.part-60.blastout mikado_prepared.part-61.blastout mikado_prepared.part-62.blastout mikado_prepared.part-63.blastout mikado_prepared.part-64.blastout mikado_prepared.part-65.blastout mikado_prepared.part-66.blastout mikado_prepared.part-67.blastout mikado_prepared.part-68.blastout mikado_prepared.part-69.blastout mikado_prepared.part-70.blastout mikado_prepared.part-71.blastout mikado_prepared.part-72.blastout mikado_prepared.part-73.blastout mikado_prepared.part-74.blastout mikado_prepared.part-75.blastout mikado_prepared.part-76.blastout mikado_prepared.part-77.blastout mikado_prepared.part-78.blastout mikado_prepared.part-79.blastout mikado_prepared.part-80.blastout mikado_prepared.part-81.blastout mikado_prepared.part-82.blastout mikado_prepared.part-83.blastout mikado_prepared.part-84.blastout mikado_prepared.part-85.blastout mikado_prepared.part-86.blastout mikado_prepared.part-87.blastout mikado_prepared.part-88.blastout mikado_prepared.part-89.blastout mikado_prepared.part-90.blastout mikado_prepared.part-91.blastout mikado_prepared.part-92.blastout mikado_prepared.part-93.blastout mikado_prepared.part-94.blastout mikado_prepared.part-95.blastout mikado_prepared.part-96.blastout mikado_prepared.part-97.blastout mikado_prepared.part-98.blastout mikado_prepared.part-99.blastout
```
