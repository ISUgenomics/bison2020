# Check to see if gene conversion is responsible for within species tree clustering


### Install GeneConv
```bash

curl -fL https://www.math.wustl.edu/~sawyer/geneconv/unix.source.tar.gz     -o unix.source.tar.gz
tar -xzf unix.source.tar.gz
cd unix.source/
gcc -std=gnu89 -DUNIX -O3 -o geneconv     geneconv.c version.c vcalc.c vtcalc.c vsetopts.c vread.c vdump.c vutil.c -lm
install -m 755 geneconv "/work/gif3/masonbrink/Olsen/01_Bison/16_geneConv/unix.source/bin"
export PATH="/work/gif3/masonbrink/Olsen/01_Bison/16_geneConv/unix.source/bin/:$PATH"
```

### Run tests on mafft aligned CDS
```bash
ln -s  ../14_MakeDuplicationTrees/01_cds/RESTCDS.trimmed.aln.fasta
ln -s ../14_MakeDuplicationTrees/01_cds/NOA1CDS.aln.fasta
python3 run_geneconv.py --type dna --outdir geneconv_dna RESTCDS.trimmed.aln.fasta  NOA1CDS.aln.fasta

#NOA1 --> error
#Only one polymorphism: Too few to analyze!
```

# tried whole duplications across all species and mafft failed to align
# tried whoel duplications from only ruminantia species and mafft failed to align. 

### Extract gene copies via alignment with minimap

```bash
cd /work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes/REST_NOA1_genomic

# NOA1_copy2 is the long one (augustus annotations from human training)
Bos_taurus_REST_copy1_g286
Bos_taurus_NOA1_copy2_g289


samtools faidx REST.genomic.fasta Bos_taurus_REST_copy1_g286 >Bos_taurus_REST_copy1_g286.fasta
samtools faidx NOA1.genomic.fasta Bos_taurus_NOA1_copy2_g289 >Bos_taurus_NOA1_copy2_g289.fasta
```

### map the genomic gene sequence from bos to all other species
```bash
cd /work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes/REST_NOA1_genomic

mkdir -p minimap_results

for genome in *.fasta; do
    name="${genome%.fasta}"

    minimap2 -t 16 \
        -x asm20 \
        -k 15 \
        -w 5 \
        -p 0 \
        -N 100 \
        -n 2 \
        -m 20 \
        -s 40 \
        -c \
        "$genome" \
        Bos_taurus_REST_copy1_g286.fasta \
        > "minimap_results/${name}.paf" \
        2> "minimap_results/${name}.log"
done

This did not give great results
```


### Use miniprot to map all the **REST** proteins to each species chromosome/chromosomes |merge coordinates |extract

```bash
cd /work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes/REST_NOA1_genomic

#optimized this to give the correct copy number without false positiives
echo "miniprot -G 200000  -t 36 -F 1 -p 0.05 --gff -C 0  --outs 0.05 --outn 1000 AllChromosomes.fasta RepresentativeProteins.fa >AllChromosomes_RepresentativeProteins.gff3" >miniprot.sh


#extract all of the genes from each species
awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     REST_regions.txt | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > REST_genomic_oriented.fasta


echo "mafft --nuc --thread 36 --memsave --ep 0 --maxiterate 1000 REST_genomic_oriented.fasta >REST_genomic_oriented.aligned.fasta 2>REST_genomic_oriented.mafft.log" >REST_genomic_orientedmafft.sh

#split the genes by clade to determine if they can be aligned with mafft
less AllChromosomes_RepresentativeProteins.gff3 |awk '$3=="mRNA" {print $1,$4,$5}' |sort -k1,1 -k2,3n |tr " " "\t" |bedtools merge -i - |sed 's/\t/:/1' |sed 's/\t/-/1' |less

#Ruminantia
Chromosome_06:5358224-5402167
Chromosome_06:5474983-5530251
Chromosome_06_pilon:45395451-45448613 -
Chromosome_06_pilon:45530817-45561974 -
NC_059163.1:45045383-45100037 -
NC_059163.1:45182013-45216276 -
NC_037333.1:72164632-72195725
NC_037333.1:72278701-72331847
NC_089270.1:42124059-42179564 -
NC_089270.1:42251134-42285759 -
NC_056059.1:72901250-72932444
NC_056059.1:73025372-73071222
NC_030813.1:72753978-72784720
NC_030813.1:72876687-72922668
JAIOJX010000025.1:139134553-139181022
JAIOJX010000025.1:139340814-139372773


#Suina
NC_010450.4:56022717-56057566
NC_010450.4:56180004-56211275
NC_062553.1:55807304-55842060
NC_062553.1:55969512-55991360
PVHT020000886.1:30478731-30510865 -


#Tylopoda + E. asinus
NC_047038.1:75810188-75873263
NC_047038.1:76035811-76089347
NC_047044.1:51944744-51962556 - 
NC_080188.1:31271966-31344514
NC_080188.1:31501766-31532128
NC_087436.1:60878296-60909084
NC_087436.1:84087301-84141813 -
NC_090827.1:75528523-75564307
NC_090827.1:75745269-75795026
NC_052179.1:141674820-141708132

awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     RuminantiaGenes.bed | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > REST_Ruminantia_genomic_oriented.fasta
awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     SuinaGenes.bed | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > REST_Suina_genomic_oriented.fasta
awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     TylopodaGenes.bed | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > REST_Tylopoda_genomic_oriented.fasta

echo "mafft --nuc --thread 36 --memsave --ep 0 --maxiterate 1000 REST_Ruminantia_genomic_oriented.fasta >REST_Ruminantia_genomic_oriented.aligned.fasta 2>RuminantiaCoordinates.mafft.log" >> REST_clade_mafft.sh
echo "mafft --nuc --thread 36 --adjustdirectionaccurately --genafpair --ep 0 --maxiterate 1000 REST_Suina_genomic_oriented.fasta >REST_Suina_genomic_oriented.aligned.fasta 2>SuinaCoordinates.mafft.log" >> REST_clade_mafft.sh
echo "mafft --nuc --thread 36 --memsave --ep 0 --maxiterate 1000 REST_Tylopoda_genomic_oriented.fasta >REST_Tylopoda_genomic_oriented.aligned.fasta 2>TylopodaCoordinates.mafft.log" >> REST_clade_mafft.sh
```


### Use miniprot to map all the **NOA1** proteins to each species chromosome/chromosomes |merge coordinates |extract

```bash
cd /work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes/REST_NOA1_genomic

#optimized this to give the correct copy number without false positiives
miniprot -G 20000  -t 36 -F 5 -p 0.6 --gff -C 0 --outs 0.3 --outn 400 AllChromosomes.fasta AllNOA1proteins.fasta > AllChromosomes_AllNOA1proteins.gff3

#merge coordinates to get the best genic representation for each locus
less AllChromosomes_AllNOA1proteins.gff3 |awk '$3=="mRNA" {print $1,$4,$5}' |sort -k1,1 -k2,3n |tr " " "\t" |bedtools merge -i - |sed 's/\t/:/1' |sed 's/\t/-/1' >NOA1ProteinsAligned.bed

#ruminantia
Chromosome_06:5422703-5423096 -
Chromosome_06:5545774-5555594 -
Chromosome_06_pilon:45366265-45383071
Chromosome_06_pilon:45509823-45510583
NC_059163.1:45016272-45035207
NC_059163.1:45158704-45161708
NC_037333.1:72216001-72217231 -
NC_037333.1:72350770-72361028 -
NC_089270.1:42099165-42114850
NC_089270.1:42231860-42232232
NC_056059.1:72951403-72952596 -
NC_056059.1:73083419-73096675 -
NC_030813.1:72803520-72806745 -
NC_030813.1:72934832-72948165 -
JAIOJX010000025.1:139186046-139218846 -
JAIOJX010000025.1:139380219-139405454 -

#suina
NC_010450.4:56070616-56083920 -
NC_010450.4:56215991-56231981 -
NC_062553.1:55863973-55867869 -
NC_062553.1:55996062-56011647 -
PVHT020000886.1:30384572-30395410 -

#tylopoda + e. asinus
NC_047038.1:75900557-75901036 -
NC_047038.1:76101039-76114849 -
NC_052179.1:141720073-141736558 -
NC_080188.1:31362912-31379257 -
NC_080188.1:31536124-31558409 -
NC_087436.1:60916198-60934673 -
NC_087436.1:84063062-84073884
NC_090827.1:75503574-75517195
NC_090827.1:75717085-75717570


#extract all of the genes from each species
awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     NOA1_regions.txt | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > NOA1_genomic_oriented.fasta

awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     RuminantiaNOA1Genes.bed | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > NOA1_Ruminantia_genomic_oriented.fasta
awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     SuinaNOA1Genes.bed | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > NOA1_Suina_genomic_oriented.fasta
awk 'NF && $1 !~ /^#/ {print $1, ($2=="-" ? "-" : "+")}'     TylopodaNOA1Genes.bed | while read -r region strand; do     if [[ "$strand" == "-" ]]; then         samtools faidx -i AllChromosomes.fasta "$region";     else         samtools faidx AllChromosomes.fasta "$region";     fi; done > NOA1_Tylopoda_genomic_oriented.fasta


echo "mafft --nuc --thread 36 --memsave --ep 0 --maxiterate 1000 NOA1_genomic_oriented.fasta >NOA1_genomic_oriented.aligned.fasta 2>NOA1_genomic_oriented.mafft.log" >NOA1_genomic_orientedmafft.sh
echo "mafft --nuc --thread 36 --memsave --ep 0 --maxiterate 1000 NOA1_Ruminantia_genomic_oriented.fasta >NOA1_Ruminantia_genomic_oriented.aligned.fasta 2>RuminantiaCoordinatesNOA1.mafft.log" >> NOA1_clade_mafft.sh
echo "mafft --nuc --thread 36 --genafpair --ep 0 --maxiterate 1000 NOA1_Suina_genomic_oriented.fasta >NOA1_Suina_genomic_oriented.aligned.fasta 2>SuinaCoordinatesNOA1.mafft.log" >> NOA1_clade_mafft.sh
echo "mafft --nuc --thread 36 --memsave --ep 0 --maxiterate 1000 NOA1_Tylopoda_genomic_oriented.fasta >NOA1_Tylopoda_genomic_oriented.aligned.fasta 2>TylopodaCoordinatesNOA1.mafft.log" >> NOA1_clade_mafft.sh