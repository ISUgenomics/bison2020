# Find where the Y is in the Bison assembly

I tried synteny to figure out where the X and Y were, but it was not very clear.
### Map Cattle genes to the Y chromosome of cattle
Can not find a gene prediction for cattle 5.1 genome, so mapping genes from cattle genome -Y to cattle genome +Y
```
#genes for UCD1.2
wget  https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/002/263/795/GCF_002263795.1_ARS-UCD1.2/GCF_002263795.1_ARS-UCD1.2_rna.fna.gz

#genome 5.1
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/003/205/GCA_000003205.6_Btau_5.0.1/GCA_000003205.6_Btau_5.0.1_genomic.fna.gz

#extract the Y chromosome
cdbfasta GCA_000003205.6_Btau_5.0.1_genomic.fna
echo "CM001061.2" |cdbyank GCA_000003205.6_Btau_5.0.1_genomic.fna.cidx >Bos5.1_Ychrom.fasta

#map genes to entire genome
echo "sh runGmap.sh GCA_000003205.6_Btau_5.0.1_genomic /work/gif/remkv6/Olsen/Bison/05_Y_Chromosome_Genes GCA_000003205.6_Btau_5.0.1_genomic.fna GCF_002263795.
1_ARS-UCD1.2_rna.fna" >gmap.sh

#runGmap.sh
##########################################################################################################################################################
#!/bin/bash

#Makes a database and searches your sequences.
#sh runGmap.sh <database name> <folder of database file ending with a "/"> <Fasta file> <query file>

#examples
#sh run_gmap.sh red_abalone_02Jun2017_5fUJu /work/GIF/remkv6/Serb/03_DavideGMAP/ red_abalone_02Jun2017_5fUJu.fasta DavideQuerydna.fasta
#sh run_gmap.sh  m.yessoensisGenome /work/GIF/remkv6/Serb/03_DavideGMAP DavideQuerydna.fasta
#sh run_gmap.sh Crassostreagigasgenome /work/GIF/remkv6/Serb/03_DavideGMAP Crassostreagigasgenome.fa DavideQuerydna.fasta


module load gmap-gsnap/2019-05-12-zjqshxf
dbname=$1
dbloc=$2
dbfasta=$3
query=$4
gmap_build -d $dbname  -D $dbloc $dbfasta
gmap -D $dbloc -d $dbname -B 5 -t 36  --input-buffer-size=1000000 --output-buffer-size=1000000 -f psl  $query >${dbname%.*}.${query%.*}.psl
###############################################################################################################################################################

#Extract genes mapping to the X and Y chromosome
ml cdbfasta; cdbfasta GCF_002263795.1_ARS-UCD1.2_rna.fna

# How many genes on the Y?
awk '$14=="CM001061.2" {print $10}' GCA_000003205.6_Btau_5.0.GCF_002263795.1_ARS-UCD1.2_rna.psl |wc
      2       2      30

# How many genes mapped to the X
awk '$14=="CM000206.6" {print $10}' GCA_000003205.6_Btau_5.0.GCF_002263795.1_ARS-UCD1.2_rna.psl |wc
      3348    3348   49689

This will not work for delimiting chromosome regions


```
