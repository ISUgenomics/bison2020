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
