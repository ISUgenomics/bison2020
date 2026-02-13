# identify duplicate coordinates for each species

Start with previously existing blasts of 1-2mb surrounding the duplication in each species, use JBrowse plots of minimap called duplications to find mid point. Get locations and length of the two duplicates and interstitial regions , use minimap to map and define borders,lengths, and interstitial regions

### Bison
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment

awk '$7<460000 && $8<460000 && $9>460000 && $10>460000' Chromosome_06_pilon45000000_Chromosome_06_pilon45000000.blastout|awk '{print $1"\t"$7"\t"$8} ' |sort -k2,3n |awk '$3>$2' |bedtools merge  -d 6000  -i -|awk '{print $0,$3-$2}' |less

Chromosome_06_pilon:45000000-46000000   365966  418895 52929
Chromosome_06_pilon:45000000-46000000   422153  443571 21418
Chromosome_06_pilon:45000000-46000000   446722  454493 7771

Chromosome_06_pilon:45000000-46000000   463492  469459 5967
Chromosome_06_pilon:45000000-46000000   472851  483043 10192
Chromosome_06_pilon:45000000-46000000   486544  503015 16471
Chromosome_06_pilon:45000000-46000000   506284  547031 40747
Chromosome_06_pilon:45000000-46000000   551310  592693 41383



```

### T. kanchil
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment

awk '$7<1245000 && $8<1245000 && $9>1245000 && $10>1245000' JAIOJX010000025.1138000000_JAIOJX010000025.1138000000.blastout|awk '{print $1"\t"$9"\t"$10} ' |awk '$3>$2' |sort -k2,3n |bedtools merge  -d 6000  -i -|awk '{print $0,$3-$2}' |less

awk '$7<1245000 && $8<1245000 && $9>1245000 && $10>1245000' JAIOJX010000025.1138000000_JAIOJX010000025.1138000000.blastout|awk '{print $1"\t"$7"\t"$8} ' |awk '$3>$2' |sort -k2,3n |bedtools merge  -d 6000  -i -|awk '{print $0,$3-$2}' |less


138000000+1251528=139,251,528
138000000+1463711=
Dup2 212,183

138000000+1046731=139,046,731
138000000+1243214=139,243,214
Dup1 196,483

Interstitial
1251528-1243214=8314


```