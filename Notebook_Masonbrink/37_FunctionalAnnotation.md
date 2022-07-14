# get functional annotations for Bison proteins

### Diamond blast to Uniprot
```
fasta-splitter.pl --n-parts 99 ../FinalGenePrediction_proteins.fasta
sed -i  '/^[^>]/s/\.//g' *part*.fasta


for f in *part*; do echo "ml gcc/10.2.0-zuvaafu;ml  diamond/2.0.4-ks7d543; ml diamond-DB; diamond blastp --query  "$f"  -d /work/LAS/BioDatabase/diamondDB/swissprot/current/swissprot  --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore stitle --strand both --query-cover .5 --id 0.5 >"${f%.*}".diamondout";done

cat *out |grep -v -i -e "hypothetical" -e "unnamed" -e "uncharacterized" |sort -k1,1V -u >DefinedGenes.tab
cat DefinedGenes.tab <(sort -u -k1,1V *out ) |sort -k1,1V -u |cut -f 1,13 >AllSPAnnotations.tab

Get the Go and kegg terms from uniprot id retrieve mapping and attribute to IDs.
less AllSPAnnotations.tab |awk  '{print $2"\t"$0}' |sed 's/\./\t/1' |cut -f 1,3-|sed 's/\t/ /2' | awk -F"\t" '{arr[$1]=arr[$1] ";" $2}END{for(i in arr)print i,arr[i]}' - Uniprot_retrieved_IDs.tab |sed 's/;//1' |sed 's/ /\t/1' |cut -f 2- |sed 's/ /\t/1' |sed 's/RecName: Full=//g' |sed 's/AltName: Full=/AltName:/g' |sed 's/Short=//g' >Uniprot_And_Terms.tab

```


### Diamond blast to NR
```
/work/gif/remkv6/Olsen/Bison/38_FunctionalAnnotation/01_NR

for f in ../01_NR/*; do ln -s $f;done

for f in *part*; do echo "ml gcc/10.2.0-zuvaafu;ml  diamond/2.0.4-ks7d543; ml diamond-DB; diamond blastp --query  "$f"  -d /work/LAS/BioDatabase/diamondDB/nr/current/nr  --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore stitle --strand both --query-cover .5 --id 0.5 >"${f%.*}".diamondout";done


cat *out |grep -v -i -e "hypothetical" -e "unnamed" -e "uncharacterized" |sort -k1,1V -u >DefinedGenes.tab
cat DefinedGenes.tab <(sort -u -k1,1V *out ) |sort -k1,1V -u |cut -f 1,13 >AllNRAnnotations.tab
```


### Combine annotations
```
awk -F"\t" '{arr[$1]=arr[$1] ";" $2}END{for(i in arr)print i,arr[i]}' 01_NR/AllNRAnnotations.tab 02_Uniprot/Uniprot_And_Terms.tab >CombinedNRandSPAnnotations.tab
sed -i 's/ /\t/1' CombinedNRandSPAnnotations.tab
```

### Generate statistics on genes and annotations

```
/work/gif/remkv6/Olsen/Bison/38_FunctionalAnnotation
#how many genes are there in the genome?
awk '$3=="gene"' ../37_Mikado_run2/FinalBisonAnnot.gff3 |wc
 24306  218754 3396848

#how many mRNAs?
grep -c ">" FinalBisonAnnot_proteins.fasta
28354


#how many annotated with NR
wc 01_NR/AllNRAnnotations.tab
  27695  260012 2405702 01_NR/AllNRAnnotations.tab

#how many annotated by Swissprot
wc 02_Uniprot/AllSPAnnotations.tab
  22543  396899 3847998 02_Uniprot/AllSPAnnotations.tab

#total number of annotations obtained.
wc CombinedNRandSPAnnotations.tab
  27698  753708 7965676 CombinedNRandSPAnnotations.tab

#what percentages of the proteins have a functional annotation?
27697/28354 = 97.7%

#how many transposon associated transcripts?
grep -i -e "transposase" -e "transcriptase" -e "retroelement" -e "helitron" -e "reverse" -e "helitron" -e "transposon"  CombinedNRandSPAnnotations.tab |wc
   3605   51718  565224

```


Attach functional annotations to mRNA in gff3s
```
awk -F"\t" '{arr[$1]=arr[$1] ";" $2}END{for(i in arr)print i,arr[i]}'  <(less FinalBisonAnnot.gff3 |awk 'substr($1,1,1)!="#"' |awk '$3=="mRNA"' |sed 's/;/\t/1'  |sed 's/ID=/ID=\t/g' |sed 's/;/;\t/1' |awk '{print $10"\t"$1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11}' |sed 's/ //9' |sed 's/ /;/9'  )  <(sed 's/ /\t/1' CombinedNRandSPAnnotations.tab) |sed 's/;;/;Note=/g' |sed 's/ ;/\t/1' |cut -f 2- |sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1' |sed 's/Note=;/Note=/g'>mRNAsAnnotated.gff3

less mRNAsAnnotated.gff3 |cut -f 9 |sed 's/ID=//g' |sed 's/Parent=//g' |sed 's/;/\t/1' |sed 's/;/\t/1'|sort -k3,3Vr |sort -k2,2 -u |sed '/^$/d' |cut -f 2- >Gene2Annotation.list

awk -F"\t" '{arr[$1]=arr[$1] ";" $2}END{for(i in arr)print i,arr[i]}'  <(less FinalBisonAnnot.gff3 |awk 'substr($1,1,1)!="#"' |awk '$3=="gene"'  |sed 's/;/\t/1' |sed 's/ID=/ID=\t/g'| cut -f 1-10 |awk '{print $10"\t"$1,$2,$3,$4,$5,$6,$7,$8,$9,$10";"}' |sed 's/ //9'  )  Gene2Annotation.list   |sed 's/;;/;Note=/g' |sed 's/Note=;/Note=/g' |sed 's/ ;/\t/1' |cut -f 2- |sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1' >genesAnnotated.gff3

#what percentage of genes were annotated
awk '$2!=""'  Gene2Annotation.list |wc
  23690  660690 7118296

23690/24306 =97.5%

awk '$3!="gene" && $3!="mRNA" && substr($1,1,1)!="#"' FinalBisonAnnot.gff3 >OtherFeatures.gff3
cat OtherFeatures.gff3 genesAnnotated.gff3 mRNAsAnnotated.gff3 |sort -k1,1V -k4,5n|head -n -1 >UnorderedFunctionalAnnotationBison.gff3
perl ../../Elk/08_RenameAgain/gff3sort/gff3sort.pl --precise --chr_order natural UnorderedFunctionalAnnotationBison.gff3  >SortedFunctionalAnnotationBison.gff3


#modify functional annotations to show in jbrowse
sed -i  's/; GO:/;Ontology_term=GO:/1' SortedFunctionalAnnotationBison.gff3
sed -i 's/; GO:/, GO:/g' SortedFunctionalAnnotationBison.gff3

ml tabix
bgzip SortedFunctionalAnnotationBison.gff3
tabix -p gff SortedFunctionalAnnotationBison.gff3.gz

```


### How many unannotated genes are associated with repetitive elements?
```
/work/gif/remkv6/Purcell/02_WhiteAbalanePseudomolecule/15_SwissProt_DIAMOND

#number of unannotated genes
awk '$3=="gene" ' SortedFunctionalAnnotationBison.gff3 |grep -v "Note" |cut -f 9 |sort|uniq|wc
616

#How many genes intersect with a repeatmasker repeat
bedtools intersect -wo -a <(awk '$3=="CDS" ' FinalBisonAnnot.gff3)  -b BuscoFixedChrs.fasta.out.gff |cut -f 9 |sed 's/;/\t/g' |sed 's/Parent=//g' |cut -f 1 |sort|uniq|grep -w -f - mRNA2Gene.list |cut -f 2 |sort|uniq >GenesIntersectRepeatmasker.list
wc GenesIntersectRepeatmasker.list
 12546  12546 120137 GenesIntersectRepeatmasker.list



#Ran some manual elimination.  If the protein was uncharacterized, hypothetical or blank it was left out, unless it was found in Bison or Bos taurus or had an annotation in both NR and UP.
less Repeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab |grep -i    -v -e "Staph" -e "Mycobact" -e "transcriptase" -e "transposon" -e "transposase" -e "Klebsiella" -e "retrovirus" -e "streptococcus" -e "ORF virus" >HandFilter_Repeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab


#grep out repeat intersected genes that are clearly transposable elements
less Repeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab |grep -i -e "Staph" -e "Mycobact" -e "transcriptase" -e "transposon" -e "transposase" -e "Klebsiella" -e "retrovirus" -e "streptococcus"  -e "ORF virus" -e "bacter" -e "transposable" >GreppedTEsRepeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab

#How many genes are eliminated via intersect and annotation intersect?
cat GreppedTEsRepeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab HandFilter_Repeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab |cut -f 1 |sort|uniq|wc
 6015    6014   58024


 cat GreppedTEsRepeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab HandFilter_Repeatmasker_geneswithCDSintersect_Annotations_ManualReduction.tab |cut -f 1 |sort|uniq >Genes2Eliminate.list

#convert the bad gene names to mRNAs
grep -w -f Genes2Eliminate.list mRNA2Gene.list |cut -f 1 >mrnasOfGenesToBeEliminated.list

#check out mRNA annotations to make sure I am not getting rid of good genes
grep -w -f <(sed '/^$/d' mrnasOfGenesToBeEliminated.list) CombinedNRandSPAnnotations.tab >AnnotationsOfmrnasOfGenesToBeEliminated.list

less HandCheckMrnas_AnnotationsOfmrnasOfGenesToBeEliminated.list |grep -i -v -e "hypothetical" -e "uncharacterized" |cut -f 1 >GoodmRNAs_HandCheckMrnas_AnnotationsOfmrnasOfGenesToBeEliminated.list

awk '{print $1}' GoodmRNAs_HandCheckMrnas_AnnotationsOfmrnasOfGenesToBeEliminated.list |grep -w -f - mRNA2Gene.list |cut -f 2 |grep -w -f - mRNA2Gene.list |cut -f 2 |sort|uniq|grep -w -f - Genes2Eliminate.list >GoodGenes_Genes2Eliminate.list
less GoodGenes_Genes2Eliminate.list|wc
      30      30     289

#imperfect list of genes to eliminate
grep -w -v -f GoodGenes_Genes2Eliminate.list Genes2Eliminate.list >FinalListOfGenesToEliminate.list

#imperfect list of mrnas to eliminate
cat  GoodmRNAs_HandCheckMrnas_AnnotationsOfmrnasOfGenesToBeEliminated.list mrnasOfGenesToBeEliminated.list |sort|uniq -c |awk '$1==1 {print $2}' >FinalListOfMrnaseToEliminate.list

grep -w -f FinalListOfMrnaseToEliminate.list mRNA2Gene.list >mRNAandGene2Eliminate.tab

#this list was imperfect as the numbers did not add up.  Few more genes to keep
grep -v  -w -f  FinalListOfGenesToEliminate.list  mRNAandGene2Eliminate.tab |cut -f 1 |grep -w -f - CombinedNRandSPAnnotations.tab >AnotherList2keep.list


awk '{print $1}'  AnotherList2keep.list |grep -v -w -f - mRNAandGene2Eliminate.tab >FinalmRNAandGene2Eliminate.tab
sed -i '/^$/d' FinalmRNAandGene2Eliminate.tab |wc

cut -f 1 FinalmRNAandGene2Eliminate.tab|sort|uniq|wc
   6073    6072   58943
cut -f 2 FinalmRNAandGene2Eliminate.tab|sort|uniq|wc
   6015    6014   58024



less FullExpressionTable.tab |awk '{print $1,$2+$3+$4+$5+$6+$7+$8+$9+$10+$11+$12+$13+$14+$15}' |awk '$2<1' >NonExpressedGenes.list



How many genes does this leave us with

24306 - 6014 = 18,280 genes
28354 - 6072 = 22,280  mRNAs

#Create final datasets of genes, transcripts, proteins and gff3
/work/gif/remkv6/Olsen/Bison/38_FunctionalAnnotation

#these totals are ok, as some genes that were called as TE were due to a few of the isoforms being TEs, but others were not.
mikado util grep -v FinalmRNAandGene2Eliminate.tab FinalBisonAnnot.gff3 >FilteredFinalBisonAnnot.gff3
less FilteredFinalBisonAnnot.gff3 |awk '$3=="gene"' |wc
 18317  164853 2237725
less FilteredFinalBisonAnnot.gff3 |awk '$3=="mRNA"' |wc
 22282  200538 3528397


```
Add functional terms as the mikado grep would not include everythign it should have
Attach functional annotations to mRNA in gff3s
```


awk -F"\t" '{arr[$1]=arr[$1] ";" $2}END{for(i in arr)print i,arr[i]}'  <(less FilteredFinalBisonAnnot.gff3 |awk 'substr($1,1,1)!="#"' |awk '$3=="mRNA"' |sed 's/;/\t/1'  |sed 's/ID=/ID=\t/g' |sed 's/;/;\t/1' |awk '{print $10"\t"$1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11}' |sed 's/ //9' |sed 's/ /;/9'  )  <(sed 's/ /\t/1' CombinedNRandSPAnnotations.tab) |sed 's/;;/;Note=/g' |sed 's/ ;/\t/1' |cut -f 2- |sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1' |sed 's/Note=;/Note=/g' |awk 'substr($1,1,5)!="Note="' >mRNAsAnnotated.gff3

awk -F"\t" '{arr[$1]=arr[$1] ";" $2}END{for(i in arr)print i,arr[i]}'  <(less FilteredFinalBisonAnnot.gff3 |awk 'substr($1,1,1)!="#"' |awk '$3=="gene"'  |sed 's/;/\t/1' |sed 's/ID=/ID=\t/g'| cut -f 1-10 |awk '{print $10"\t"$1,$2,$3,$4,$5,$6,$7,$8,$9,$10";"}' |sed 's/ //9'  )  Gene2Annotation.list   |sed 's/;;/;Note=/g' |sed 's/Note=;/Note=/g' |sed 's/ ;/\t/1' |cut -f 2- |sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1'|sed 's/ /\t/1' |awk 'substr($1,1,5)!="Note="' |sed '/^$/d' >genesAnnotated.gff3



awk '$3!="gene" && $3!="mRNA" && substr($1,1,1)!="#"' FilteredFinalBisonAnnot.gff3 >FilteredFinalBisonAnnot.gff3_OtherFeatures.gff3
cat FilteredFinalBisonAnnot.gff3_OtherFeatures.gff3 genesAnnotated.gff3 mRNAsAnnotated.gff3 |sort -k1,1V -k4,5n|awk '$3!="superlocus" && $3!="three_prime_UTR" && $3!="five_prime_UTR"' |sed  's/Note=Note=/Note=/g' >UnorderedFunctionalAnnotationBison.gff3
perl ../../Elk/08_RenameAgain/gff3sort/gff3sort.pl --precise --chr_order natural UnorderedFunctionalAnnotationBison.gff3  >SortedFunctionalAnnotationBison.gff3


#modify functional annotations to show in jbrowse
sed -i  's/;GO:/;Ontology_term=GO:/1' SortedFunctionalAnnotationBison.gff3
sed -i 's/; GO:/, GO:/g' SortedFunctionalAnnotationBison.gff3


#rename genes and mrnas
 ml maker
singularity shell "/opt/rit/singularity/images/maker/2.31.10_3.1/maker.simg"

awk '$3=="mRNA"' SortedFunctionalAnnotationBison.gff3 |sed 's/ID=//g' |sed 's/Parent=//g' |sed 's/;/\t/g' |cut -f 9,10 |cut -f 1 |sort -k1,1V |uniq| awk '{print $1"\tBisbis_mRNA"NR}' >RenameIds.map
awk '$3=="mRNA"' SortedFunctionalAnnotationBison.gff3 |sed 's/ID=//g' |sed 's/Parent=//g' |sed 's/;/\t/g' |cut -f 9,10 |cut -f 2 |sort|uniq| awk '{print $1"\tBisbis_gene"NR}' >>RenameIds.map

 map_gff_ids RenameIds.map SortedFunctionalAnnotationBison.gff3
ml tabix
bgzip SortedFunctionalAnnotationBison.gff3
tabix -p gff SortedFunctionalAnnotationBison.gff3.gz

```

### Stats
```
gene length
awk '$3=="gene" {print $5-$4}' SortedFunctionalAnnotationBison.gff3 |summary.sh
Total:  738,546,387
Count:  18,317
Mean:   40,320
Median: 17,890
Min:    140
Max:    1,318,734

mrna length
awk '$3=="mRNA" {print $5-$4}' SortedFunctionalAnnotationBison.gff3 |summary.sh
Total:  874,202,272
Count:  22,282
Mean:   39,233
Median: 17,948
Min:    140
Max:    1,318,734

CDS length
awk '$3=="CDS" {print $5-$4}' SortedFunctionalAnnotationBison.gff3 |summary.sh
Total:  36,904,538
Count:  251,607
Mean:   146
Median: 115
Min:    0
Max:    14,901


awk '$3=="gene" ' SortedFunctionalAnnotationBison.gff3 |grep -c "Note"
18317
remkv6@nova021 [/work/gif/remkv6/Olsen/Bison/38_FunctionalAnnotation] $ awk '$3=="gene" ' SortedFunctionalAnnotationBison.gff3 |wc
  18317  490194 7895786
awk '$3=="mRNA" ' SortedFunctionalAnnotationBison.gff3 |grep -c "Note"
  21912
awk '$3=="mRNA" ' SortedFunctionalAnnotationBison.gff3 |wc
    22282  578143 9637934

18317/18317 = 100% of genes annotated
21912/22282 = 98.3% of mRNAs annotated



```
