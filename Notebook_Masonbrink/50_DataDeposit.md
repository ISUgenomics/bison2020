# Deposit Bison genome, annotation, nanopore, and hiC


**Nanopore Locations**
```
/work/gif5/archiveNova/Olsen/bison/1417_092719_Bison1-1.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-2.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-3.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-4.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-5.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-2-1.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-2.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-3.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-4.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-5.fastq
```


**HiC Location**
```
/work/gif5/archiveNova/Olsen/PhaseGenomics2020/bison-olsen_S3HiC_R1.fastq
/work/gif5/archiveNova/Olsen/PhaseGenomics2020/bison-olsen_S3HiC_R2.fastq
```

**Genome Location Unmodified for Deposition**
```
/work/gif4/gif/remkv6/Olsen/Bison/40_FinalFileSet/FinalBisonGenome.fasta
```
**Genome Annotation Unmodified for Deposition**
```
/work/gif4/gif/remkv6/Olsen/Bison/40_FinalFileSet/SortedFunctionalAnnotationBison.gff3
```

Format the annotation for deposition to NCBI
```
/work/gif3/masonbrink/Olsen/01_Bison/11_NCBIAnnotationSubmission
```
Gene
```

```
### Rerun functional annotations for bison and tutorial

```
#create proteins
ml micromamba; source activate cufflinks; gffread -g FinalBisonGenome.fasta  NoFunctionAnnotationBison.gff3 -y BisonProteins.fasta
#remove stops
sed -i 's/\.//g'  BisonProteins.fasta

#run diamond blastp to nr
echo "sh runMegablastNR.sh BisonProteins.fasta" >Blast.sh


############################################
#!/bin/bash

ml gcc/10.2.0-zuvaafu;ml  diamond/2.0.4-ks7d543; ml diamond-DB;
FASTA="$1"
diamond blastp \
--query ${FASTA} \
-d /work/LAS/BioDatabase/diamondDB/nr/current/nr \
--outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore stitle \
--strand both \
--query-cover .5 \
--id 0.5  > ${FASTA%.*}.vs.nr.diamond.out
############################################
```

### Compute genome coverage

#total length of gridion nanopore reads  
95,385,388,928
#total length of the genome
2,668,100,252



Fixing errors for bison annotation submission
```
/work/gif3/masonbrink/Olsen/01_Bison/11_NCBIAnnotationSubmission


#extracting product names
less BisonProteins.vs.nr.diamond.out |grep -v "hypothetical" |grep -v "unnamed" |grep -v "uncharacterized" |cut -f 1,13 | sort -k1,1 -u |awk '{print $1"\t"$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14}' |sed 's/ \[.*//g' |sed 's/PREDICTED: //g' |sed 's/LOW QUALITY PROTEIN: //g'  |sed 's/, partial.*//g' |sed 's/, mitochondrial.*//g' |sed 's/isoform.*//g' |sed 's/Homo sapiens //g' |awk -F "\t" '{print $1"\tproduct="$2$3}'  >NCBInrProduct.tab

awk -F'\t' 'BEGIN{OFS="\t"} NR==FNR{gsub(/\r/,""); p[$1]=$2; next} $3=="CDS" && match($9,/Parent=([^;]+)/,a) && (a[1] in p) && $9!~/;product=/{ $9=$9";"p[a[1]] } {print}' NCBInrProduct.tab AltSpliceFixedFilteredBisonAnnotation.gff3 > updated.gff3

#extracting those genes that multiple alternatively spliced transcripts
less FilteredBisonAnnotation.gff3 |awk '$3=="mRNA" {print $9{print $2}' >AltSplicedGenes.list


#Adds a note for alt spliced genes
awk -F"\t" 'BEGIN{OFS="\t"} NR==FNR{g[$1]; next} $3=="mRNA"{for(id in g) if($9 ~ id) {$9=$9";Note=alternatively spliced"}}1' AltSplicedGenes.list updated.gff3 > output.gff3

./table2asn   -t template.sbt   -i FinalBisonGenome.fasta   -f FixedOpenReadingFrames.gff3   -o annotation.sqn   -locus-tag-prefix ACX1CE   -M n -euk   -j "[organism=Bison bison] [moltype=genomic DNA]"   -gaps-min 100 -l proximity-ligation -usemt 12 -Z   -V vbt -c efw -U -W -split-dr

grep "Error" annotation.val |less
```

**Fixes FATAL: CONTAINED_CDS: 2836 coding regions are completely contained in another coding region.**
```
#appears to have genes from many different chromosomes
Chromosome_01_pilon:2486641-2486967
Chromosome_Y_pilon:30530945-30531140

runtables_0.sub:./table2asn   -t template.sbt   -i FinalBisonGenome.fasta   -f AltSpliceFixedFilteredBisonAnnotation.gff3  -o AltSpliceFixedFilteredBisonAnnotation_annotation.sqn   -locus-tag-prefix ACX1CE   -M n -euk   -j "[organism=Bison bison] [moltype=genomic DNA]"    -gaps-unknown 500 -l proximity-ligation -usemt 36 -Z -split-dr
runtables_1.sub:./table2asn   -t template.sbt   -i FinalBisonGenome.fasta   -f FixedOpenReadingFrames.gff3  -o FixedOpenReadingFrames_annotation.sqn   -locus-tag-prefix ACX1CE   -M n -euk   -j "[organism=Bison bison] [moltype=genomic DNA]"  -gaps-unknown 500 -l proximity-ligation -usemt 36 -Z -split-dr
runtables_2.sub:./table2asn   -t template.sbt   -i FinalBisonGenome.fasta   -f NoFunctionAnnotationBison.gff3  -o NoFunctionAnnotationBison_annotation.sqn   -locus-tag-prefix ACX1CE   -M n -euk   -j "[organism=Bison bison] [moltype=genomic DNA]" -gaps-unknown 500 -l proximity-ligation -usemt 36 -Z -split-dr

```

FATAL: CONTAINED_CDS: 2773 coding regions are completely contained in another coding region.
```
#It seems that some CDS's in the annotation had their own ID=, but they were all the same across the same mRNA. I think this was causing the errors 
sed -i 's/ID=CDS.*Parent=/Parent=/g' NoFunctionAnnotationBison.gff3
Did not fix. 

Looking at scn, it seems I had agat give individual ID= to each CDS and exon.
agat_convert_sp_gxf2gxf.pl --gff  NoFunctionAnnotationBison.gff3 -o AGATNoFunctionAnnotationBison.gff3
did not fix

sorted, did not fix

# added a -T (taxonomy lookup) to the command and it removed those errors I thought, but could not repeat it. 
./table2asn   -t template.sbt   -i FinalBisonGenomeRenamedupperN.fasta   -f SortedAGATNoFunctionAnnotationBison.gff3  -o AGATNoFunctionAnnotationBison_annotation.sqn -T  -locus-tag-prefix ACX1CE   -M n -euk   -j "[organism=Bison bison] [moltype=genomic DNA] [gcode=1]" -gaps-unknown 500 -l proximity-ligation -usemt 36 -Z

```


**incorrect boundary issue**
```
#PROTEIN_NAMES: All proteins have same name "hypothetical protein"
#BAD_GENE_STRAND: 3 feature locations conflict with gene location strands


agat_sp_fix_features_locations_duplicated.pl --gff NoFunctionAnnotationBison.gff3 -o fixFeaturesNoFunctionAnnotationBison.gff3

./table2asn   -t template.sbt   -i FinalBisonGenomeRenamedupperN.fasta   -f fixFeaturesNoFunctionAnnotationBison.gff3  -o fixFeaturesNoFunctionAnnotationBison_annotation.sqn -T  -locus-tag-prefix ACX1CE   -M n -euk   -j "[organism=Bison bison] [moltype=genomic DNA] [gcode=1]" -gaps-unknown 100 -l proximity-ligation -usemt 36 -Z
