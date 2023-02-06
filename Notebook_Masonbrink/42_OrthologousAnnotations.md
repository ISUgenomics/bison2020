# Create unique annotations for each orthogroup based on blast hits to NR and Uniprot


### NR blast
```
for f in ../43_Orthofinder_FinalGeneSet/ReadyFastaSeqs/*fasta; do ln -s $f;done
cat *fasta >AllFastas.fasta

fasta-splitter.pl --n-parts 99 AllFastas.fasta
cp ~/common_scripts/runMegablastNR.sh .
for f in *part*; do echo "sh runMegablastNR.sh "$f;done >NRblast.sh
```

### UP blast
```
for f in *part*; do echo "ml gcc/10.2.0-zuvaafu;ml  diamond/2.0.4-ks7d543; ml diamond-DB; diamond blastp --query  "$f"  -d /work/LAS/BioDatabase/diamondDB/swissprot/current/swissprot  --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore stitle --strand both --query-cover .5 --id 0.5 >"${f%.*}".diamondout";done >SP_Blast.sh
```

# Create orthologous annotations
```
cat *AllFastas*diamondout |sort -u -k1,1 |cut -f 1,13- >AllSPAnnotations.tab
sed 's/RecName: Full=//g' AllSPAnnotations.tab |sed 's/AltName: Full=//g' |sed 's/Flags.*//g' |sed 's/=//g' |sed 's/://g' |sed 's/\[//g' |sed 's/\]//g' |sed 's/;.*//g' >FormattedSPAnnotations.tab

cat *AllFastas*NRblast |sort -u -k1,1 |cut -f 1,13- >AllNRAnnotations.tab
less AllNRAnnotations.tab |sed 's/PREDICTED://g' |sed 's/;//g' |sed 's/\[.*//g' |sed 's/LOW QUALITY PROTEIN://g' |grep -v "hypothetical" >FormattedNRAnnotations.tab

#get GO terms and Kegg terms
less FormattedSPAnnotations.tab |awk '{print $2}' |sort|uniq >SPterms.list


ln -s ../43_Orthofinder_FinalGeneSet/ReadyFastaSeqs/Results_Oct26/WorkingDirectory/Orthogroups.tab


less Orthogroups.tab |awk 'NR>1 ' |cut -f 2- |while read line; do echo $line |tr "," "\n" |tr "\t" "\n" |tr " " "\n" |sed
 '/^$/d'  |grep -w -f - FormattedSPAnnotations.tab|cut -f 2- |sed 's/method:/\t/g' |tr "\t" "\n" |sed 's/;//g' |sed -e 's/ *$//g' -e 's/^ *//g'|sed 's/ %0A//g'|sort|uniq -c|sed 's/^ *//' |sort -k1,1nr|tr "\n" ";"|sed 's/_//g' |sed 's/ /_/g' |awk '{print $0}' >>OrthoAnnotsSP.tsv;done &

less Orthogroups.tab |awk 'NR>1 ' |cut -f 2- |while read line; do echo $line |tr "," "\n" |tr "\t" "\n" |tr " " "\n" |sed
 '/^$/d'  |grep -w -f - FormattedNRAnnotations.tab|cut -f 2- |sed 's/method:/\t/g' |tr "\t" "\n" |sed 's/;//g' |sed -e 's/ *$//g' -e 's/^ *//g'|sed 's/ %0A//g'|sort|uniq -c|sed 's/^ *//' |sort -k1,1nr|tr "\n" ";"|sed 's/_//g' |sed 's/ /_/g' |awk '{print $0}' >>OrthoAnnotsNR.tsv;done &








less Orthofinder.tsv |awk 'NR==20 ' |cut -f 2- |tr "," "\n" |tr "\t" "\n" |tr " " "\n" |sed '/^$/d'  |grep -w -f - RefinedProteinDefinitionsAllAndHgly.tab|cut -f 2- |sed 's/method:/\t/g' |tr "\t" "\n" |sed 's/;//g' |sed -e 's/ *$//g' -e 's/^ *//g'|sed 's/ %0A//g'|sort|uniq -c|sed 's/^ *//' |sort -k1,1nr|tr "\n" ";"|sed 's/_//g' |sed 's/ /_/g' |awk '{print NR,$0}'
```