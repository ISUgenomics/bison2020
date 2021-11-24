# My busco protein/transcript is low, why? Running orthofinder


Format sequences to run
```
/work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs

cp ../../14_AlignRelatedSpecies/BosTaurusProteins.fasta .
cp ../../14_AlignRelatedSpecies/ElkProteins.fasta .
sed -i 's/\.//g' *

#be sure to remove all non protein characters from your fastas!

ln -s ../../22_mikado/PrimaryPeptideCollapsedmikadoprepared.proteins.fasta
```

Start diamond alignments
```
ml gcc/10.2.0-zuvaafu;ml orthofinder/2.5.2-py3-z2m2odr; ml diamond
orthofinder -a 36 -t 36 -f FastaSeqs/ -op -S diamond

diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast0_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast1_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast0_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast2_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast0_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast1_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast2_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast1_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov18/WorkingDirectory/Blast2_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
```

### Run orthofinder
```
 ml gcc/10.2.0-zuvaafu;ml orthofinder/2.5.2-py3-z2m2odr; ml diamond
orthofinder -a 36 -t 36 -f FastaSeqs/ -op -S diamond
orthofinder -a 36 -t 36 -b FastaSeqs/Results_Nov18/WorkingDirectory/ -S diamond
```



### Statistical results
```
BosTaurus       ElkProteinsFixed        NodotsPrimaryPeptideCollapsedmikadoprepared.proteins
Number of genes 63872   33433   22230
Number of genes in orthogroups  51695   27860   17293
Number of unassigned genes      12177   5573    4937
Percentage of genes in orthogroups      80.9    83.3    77.8
Percentage of unassigned genes  19.1    16.7    22.2
Number of orthogroups containing species        17366   15682   14955
Percentage of orthogroups containing species    98.1    88.6    84.5
Number of species-specific orthogroups  6       1       5
Number of genes in species-specific orthogroups 27      4       17
Percentage of genes in species-specific orthogroups     0.0     0.0     0.1


Number of genes per-species in orthogroup       Number of orthogroups   Number of orthogroups   Number of orthogroups
'0      340     2024    2751
'1      7335    8967    13423
'2      3529    3813    1196
'3      2025    1611    203
'4      1329    672     71
'5      883     324     28
'6      576     136     8
'7      408     78      5
'8      312     33      3
'9      224     21      4
'10     161     9       1
11-15   373     18      5
16-20   128     0       1
21-50   82      0       7
51-100  1       0       0
101-150 0       0       0
151-200 0       0       0
201-500 0       0       0
501-1000        0       0       0
'1001+  0       0       0


```


# Rerun orthofinder with the published NCBI Bison Annotation and the fuller set of proteins (mikado.subloci.gff3 focused)
```
/work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs
ln -s ../../26_ncbibisonBusco/GCF_000754665.1_Bison_UMD1.0_protein.faa NCBIbisonAnnot.fasta
ln -s ../../22_mikado/Collapsedmikadosubloci.proteins.fasta

/work/gif/remkv6/Olsen/Bison/25_Orthofinder

ml gcc/10.2.0-zuvaafu;ml orthofinder/2.5.2-py3-z2m2odr; ml diamond
orthofinder -a 36 -t 36 -f FastaSeqs/ -op -S diamond
```
Creates the scripts below
```
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast0_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast1_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast0_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast1_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species3.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast3_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies3 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast0_3.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species3.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast3_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies3 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast1_3.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies0 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast2_0.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species0.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast0_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies1 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast2_1.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species1.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast1_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies3 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species3.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast3_3.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species3.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast3_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies3 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast2_3.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
ml diamond;diamond blastp -d /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/diamondDBSpecies2 -q /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Species2.fa -o /work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs/Results_Nov19/WorkingDirectory/Blast2_2.txt --more-sensitive -p 36 --quiet -e 0.001 --compress 1
```


### Explore orthofinder to see which genes are missing and which are novel.

How many orthogroups are missing from my Bison annotation that are in the Bison NCBI annotation?
```
less Orthogroups.GeneCount.csv |awk '$3==0 && $5>0'|wc
   3840   23040   80994
```

How many orthogroups are in my annotation that are missing from ncbi bison annotation?
```
less Orthogroups.GeneCount.csv |awk '$3>0 && $5==0'|wc
   2446   14676   51538
```

How many orthogroups are in my bison annotation that are not in any of the other species?
```
less Orthogroups.GeneCount.csv |awk '$3>0 && $4==0 && $2==0 && $5==0'|wc
    204    1224    4360
```

How many orthogroups are in every other species, but not in my bison annotation?
```
less Orthogroups.GeneCount.csv |awk '$3==0 && $4>0 && $2>0 && $5>0'|wc
   2133   12798   45106
```

How many NCBI bison genes are in the orthogroups that my annotation misses?
```
less Orthogroups.GeneCount.csv |awk '$3==0 && $4>0 && $2>0 && $5>0'|cut -f 1 |while read line; do grep "$line" Orthogroups.csv; done |cut -f 5 |tr "," "\n" |sed 's/ //g' |sort|uniq|wc
   3307    3307   51738
less Orthogroups.GeneCount.csv |awk '$3==0 && $4>0 && $2>0 && $5>0'|cut -f 1 |while read line; do grep "$line" Orthogroups.csv; done |cut -f 5 |tr "," "\n" |sed 's/ //g' |sort|uniq|cdbyank ../../NCBIbisonAnnot.fasta.cidx >../../../MissingNCBIBisonProtein2Align.fasta
```

### Align Missing Bison Genes
```
/work/gif/remkv6/Olsen/Bison/32_FindMissingGenes

ln -s ../25_Orthofinder/MissingNCBIBisonProtein2Align.fasta
ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta

ml miniconda3; source activate genomethreader;gth -genomic BisonbisonGenome.fasta -protein  MissingNCBIBisonProtein2Align.fasta -gff3out -o NcbiBisonMissing -force -skipalignmentout
```
