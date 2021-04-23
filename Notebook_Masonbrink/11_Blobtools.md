# Run blobtools on the Bison genome

### Set up blast of contigs to NT
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/02_megablast

ln -s ../../07_ContigPurge/BigContigs.fasta
ln -s ../../07_ContigPurge/LittleContigs.fasta

fasta-splitter.pl --n-parts 31 BigContigs.fasta
fasta-splitter.pl --n-parts 40  LittleContigs.fasta


for f in *part* ; do echo "sh runMegablast.sh "$f;done >blast.sh
```

runMegablast.sh
```
#!/bin/bash
#wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/taxdb.tar.gz
#tar -zxvf taxdb.tar.gz

ml gcc/10.2.0-zuvaafu; ml blast-plus/2.11.0-py3-4pqzweg
FASTA="$1"
blastn \
-task blastn \
-query ${FASTA} \
-db /work/gif/databases/Blast/NT-DB/nt \
-outfmt '6 qseqid staxids bitscore std sscinames sskingdoms stitle' \
-culling_limit 10 \
-num_threads 36 \
-evalue 1e-3 \
-out ${FASTA%.**}.vs.nt.cul5.1e25.megablast.out

```
