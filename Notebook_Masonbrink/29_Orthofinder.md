# My busco protein/transcript is low, why? Running orthofinder


Format sequences to run
```
/work/gif/remkv6/Olsen/Bison/25_Orthofinder/FastaSeqs

cp ../../14_AlignRelatedSpecies/BosTaurusProteins.fasta .
cp ../../14_AlignRelatedSpecies/ElkProteins.fasta .
sed -i 's/\.$//g' *


awk '{print $1}' ../../22_mikado/Collapsedmikado.subloci.proteins.fasta >MyBison.fasta
sed -i 's/\.$//g' MyBison.fasta
```

Start diamond alignments
```
orthofinder -a 36 -t 36 -f FastaSeqs/ -op -S diamond >diamond2.sh
less diamond2.sh |awk 'NR>18' >diamondRun.sh
```
