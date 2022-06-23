# genomethreader alignments to th enew busco fixed genome are not completing in a reasonable timeframe, need to gmap

```
sh runGmap.sh BUSCOFixedChrs.fasta /work/gif/remkv6/Olsen/Bison/36_GmapBison BuscoFixedChrs.fasta Collapsedmikadoloci.trancripts.fasta
#!/bin/bash

#Makes a database and searches your sequences.
#sh runGmap.sh <database name> <folder of database file ending with a "/"> <Fasta file> <query file>

#examples
#sh run_gmap.sh red_abalone_02Jun2017_5fUJu /work/GIF/remkv6/Serb/03_DavideGMAP/ red_abalone_02Jun2017_5fUJu.fasta DavideQuerydna.fasta
#sh run_gmap.sh  m.yessoensisGenome /work/GIF/remkv6/Serb/03_DavideGMAP DavideQuerydna.fasta
#sh run_gmap.sh Crassostreagigasgenome /work/GIF/remkv6/Serb/03_DavideGMAP Crassostreagigasgenome.fa DavideQuerydna.fasta


module load gmap-gsnap/2018-07-04-gtu46xu
dbname=$1
dbloc=$2
dbfasta=$3
query=$4
gmap_build -d $dbname  -D $dbloc $dbfasta
gmap -D $dbloc -d $dbname -n 1 -B 5 -t 16  --input-buffer-size=1000000 --output-buffer-size=1000000 -f gff3_gene  $query >${dbname%.*}.${query%.*}.gff3

```

### How many genes mapped
```
awk '$3=="gene"' BUSCOFixedChrs.Collapsedmikadoloci.transcripts.gff3 |wc
  45228  407052 6792932
```


### Gmap transcripts from published bison sequence
```

sh runGmap.sh BUSCOFixedChrs.fasta /work/gif/remkv6/Olsen/Bison/36_GmapBison/ BuscoFixedChrs.fasta GCF_000754665.1_Bison_UMD1.0_cds_from_genomic.fna

#how many are there to align
grep -c ">" ../26_ncbibisonBusco/GCF_000754665.1_Bison_UMD1.0_cds_from_genomic.fna
35692

#how many aligned?
remkv6@novawide058 [/work/gif/remkv6/Olsen/Bison/37_Mikado_run2] $ awk '$3=="gene"' BUSCOFixedChrs.GCF_000754665.1_Bison_UMD1.0_cds_from_genomic.gff3 |wc
  35625  320625 6096896

```
