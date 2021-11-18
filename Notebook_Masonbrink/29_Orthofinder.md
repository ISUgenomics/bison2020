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
 ml gcc/10.2.0-zuvaafu;ml orthofinder/2.5.2-py3-z2m2odr
orthofinder -a 36 -t 36 -f FastaSeqs/ -op -S diamond
orthofinder -a 36 -t 36 -b FastaSeqs/Results_Nov18/WorkingDirectory/ -S diamond
```
