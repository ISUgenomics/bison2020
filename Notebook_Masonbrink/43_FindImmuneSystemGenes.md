# Find immune system genes in the genomes
```
/work/gif/remkv6/Olsen/Bison/42_ImmuneSystemGeneComparison

#reformat steven's gene list to have accessions and descriptive names
less ReformattedStevensList.vs.nr.diamond.out |sort -k1,1 -u |awk '{print $1}' |cdbyank ReformattedStevensList.fasta.cidx |tr "\n" " " |sed 's/>/\n>/g' |sed 's/ /#/1' |sed 's/ //g' |sed '/^$/d' |paste  <(sort -k1,1 -u ReformattedStevensList.vs.nr.diamond.out|cut -f 13) - |sed 's/>.*#/#/g' |sed 's/^/>/1' |sed 's/\t#/\n/g' |sed 's/ /#/1' |sed 's/ /_/g' >RenamedImmuneSystemGenes.fasta

# get all the proteins from the orthogroups into one file to blast against
/work/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet/ReadyFastaSeqs
cat *fasta >../../42_ImmuneSystemGeneComparison/AllOrthoFastas.fasta
makeblastdb -in AllOrthoFastas.fasta -db prot
blastx -query RenamedImmuneSystemGenes.fasta -db AllOrthoFastas.fasta -outfmt "6 std qcovs" -num_threads 36 -out Immune2AllPredictedProteins.blastout

# searching for orthologs of 95 immune system proteins.  Should be 380 total if everyone had one, but some had two...
less Immune2AllPredictedProteins.blastout |awk '$3>70' |awk '{if($8>$7) {print $1,$2,$8-$7,$14}else {print $1,$2,$7-$8,$14}}' |awk '($4*.7)<$3' |wc
    396    1584   39338
less Immune2AllPredictedProteins.blastout |awk '$3>70' |awk '{if($8>$7) {print $1,$2,$8-$7,$14}else {print $1,$2,$7-$8,$14}}' |awk '($4*.7)<$3' |tr " " "\t" |cut -f 1,2 >Immune2Orthologs.list

less Immune2Orthologs.list |cut -f 2 |sort|uniq|grep -w -f - <(sed 's/,/\t/g' Orthogroups.tab|sed 's/\r//g') >ImmunOrthogroups.tab



# add the genes that do not have a immune system annotation
less ImmunOrthogroups.tab |cut -f 2- |sed 's/\t/ /g' |sed 's/,//g'   |while read line; do echo $line|tr " " "\n" |sed 's/ //g' |sed '/^$/d' |sed 's/,//g' |sed 's/\r//g'  ;done |sed 's/^/\t/g' |sort|uniq|awk 'NR>1' |cat Immune2Orthologs.list - |sort -k2,2 -u >NewImmune2Orthologs.list


Ortholog annotation
less ImmunOrthogroups.tab |cut -f 2- |sed 's/\t/ /g' |sed 's/,//g'   |while read line; do echo $line|tr " " "\n" |sed 's/ //g' |sed '/^$/d'  |sed 's/,//g' |sed 's/\r//g' |grep -w -f - NewImmune2Orthologs.list|awk '{print $1}' |sort|uniq -c |tr "\n" " " |awk '{print $0}';done |paste <(cut -f 1 ImmunOrthogroups.tab) - >OrthologousAnnotations_ImmuneGenes.tab

```
