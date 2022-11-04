# Run Orthofinder on bison, cattle, elk, and NCBI's bison to get orthologues

### setup and get clearly named proteins for comparison
```
/work/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet
```
my bison
```
ln -s ../38_FunctionalAnnotation/SortedFunctionalAnnotationBison.gff3
ln -s ../39_Expression/BuscoFixedChrs.fasta

ml cufflinks;gffread -g BuscoFixedChrs.fasta  <(sed 's/Name=.*//g' SortedFunctionalAnnotationBison.gff3) -x Bison_transcripts.fasta
 -y Bison_proteins.fasta
 less Bison_proteins.fasta |awk '{print $1}' |sed 's/\.//g' >RTGBison_proteins.fasta
```
Bos taurus
```
less BosTaurs_proteins.fasta
```
NCBI Bison
```
less NCBIbisonAnnot.fasta |awk '{print $1}' >RTGNCBIbison_proteins.fasta

```
Rocky mountain elk
```
less ElkProteins.fasta |awk '{print $1}' >RTGElk_proteins.fasta
```

### Set up the Diamond blasts
```
/work/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet/ReadyFastaSeqs
ln -s ../RTGNCBIbison_proteins.fasta
ln -s ../RTGElk_proteins.fasta
ln -s ../RTGBison_proteins.fasta
ln -s ../BosTaurs_proteins.fasta

/work/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet
ml gcc/10.2.0-zuvaafu;ml orthofinder/2.5.2-py3-z2m2odr; ml diamond
orthofinder -a 36 -t 36 -f ReadyFastaSeqs/ -op -S diamond
```
Run Orthofinder on diamond results
```

```

### Extract gene counts and genes for each orthogroup
Bos taurus
```
less BosTaurs_proteins__v__RTGBison_proteins.csv |cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |awk  '{arr[$1]=arr[$1] "," $2}END{for(i in arr)print i"\t"arr[i]}' |sed 's/,//1' |sort -k1,1nr  > ../BosOrthogroupGenes.tab
less BosTaurs_proteins__v__RTGBison_proteins.csv |cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |cut -f 1 |sort|uniq -c |tr " " "\t" > ../BosGeneCounts.tab
```
My Bison
```
less RTGBison_proteins__v__BosTaurs_proteins.csv |cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |awk  '{arr[$1]=arr[$1] "," $2}END{for(i in arr)print i"\t"arr[i]}' |sed 's/,//1' |sort -k1,1nr  > ../BisonOrthogroupGenes.tab
less RTGBison_proteins__v__BosTaurs_proteins.csv|cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |cut -f 1 |sort|uniq -c |tr " " "\t" > ../BisonGeneCounts.tab
```
Elk
```
less RTGElk_proteins__v__BosTaurs_proteins.csv|cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |awk  '{arr[$1]=arr[$1] "," $2}END{for(i in arr)print i"\t"arr[i]}' |sed 's/,//1' |sort -k1,1nr  > ../ElkOrthogroupGenes.tab
less RTGElk_proteins__v__BosTaurs_proteins.csv|cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |cut -f 1 |sort|uniq -c |tr " " "\t" > ../ElkGeneCounts.tab
```

NCBI Bison
```
less RTGNCBIbison_proteins__v__BosTaurs_proteins.csv|cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |awk  '{arr[$1]=arr[$1] "," $2}END{for(i in arr)print i"\t"arr[i]}' |sed 's/,//1' |sort -k1,1nr  > ../NCBOBisonOrthogroupGenes.tab
less RTGNCBIbison_proteins__v__BosTaurs_proteins.csv|cut -f 1,2 |sort|uniq| awk 'substr($1,1,2)=="OG"' |sed 's/, .*//g' |cut -f 1 |sort|uniq -c |tr " " "\t" > ../NCBIBisonGeneCounts.tab
```
