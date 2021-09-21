# Map Trinity transcripts to the Bison genome
```
/work/gif/remkv6/Olsen/Bison/23_MapTrinity

ln -s /work/gif/severin/Olsen/Bison2020/03_Trinity/trinity_out_dir/Trinity-GG.fasta

# grab transcripts above 5kb
bioawk -c fastx '{print $name,length($seq)}' Trinity-GG.fasta |awk '$2>5000{print $1}' |cdbyank Trinity-GG.fasta.cidx >FilteredTrinity5k.fasta

echo "sh runGmap.sh BisonbisonGenome /work/gif/remkv6/Olsen/Bison/23_MapTrinity/ BisonbisonGenome.fasta FilteredTrinity5k.fasta " >MapTrinity.sh
```

runGmap.sh
```
#!/bin/bash

#Makes a database and searches your sequences.
#sh runGmap.sh <database name> <folder of database file ending with a "/"> <Fasta file> <query file>

module load gmap-gsnap/2017-06-16-4oy56bt
dbname=$1
dbloc=$2
dbfasta=$3
query=$4
gmap_build -d $dbname  -D $dbloc $dbfasta
gmap -D $dbloc -d $dbname -B 5 -t 35  --input-buffer-size=1000000 --output-buffer-size=1000000 -f gff3_gene  $query >${dbname%.*}.${query%.*}.gff3
```

Filter the output to have primary alignmetn only
```
/work/gif/remkv6/Olsen/Bison/22_mikado
less BisonbisonGenome.FilteredTrinity5k.gff3 |grep -e "mrna1" -e "path1" >PrimaryPathTrinity.gff3

```
