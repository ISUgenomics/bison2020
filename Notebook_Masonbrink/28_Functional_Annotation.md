# Annotate those Bison genes


#grab existing functions from bos taurus
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies
less BosTaurusProteins.fasta |grep ">" |sed 's/\] \[/\t/g' |cut -f 1,3 |sed 's/\[/\t/1' |cut -f 1,3 |sed 's/protein=//g' |sed 's/>//g' >BosProt2Function.tab

```
