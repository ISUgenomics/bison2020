# Find the Y and X chromosomes in bison

### minimap of cattle 5.0.1 genome
```
/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/02_3d-dnaRepCov

#cattle genome with Y
cp /work/gif/remkv6/Olsen/Bison/04_Synteny/01_Cattle/GCF_002263795.1_ARS-UCD1.2_genomic.fna .
ml minimap2/2.2-py2-x2lyc3y; minimap2 -ax asm5 assembly.FINAL.fasta GCA_000003205.6_Btau_5.0.1_genomic.fna >CattleToBison.sam

#Filter out only those that are Y hits
awk '$1=="CM001061.2"' CattleToBison.sam >AllChrYCattle2Bison.sam
awk '{print $1,$2,$3,$4,length($6)}'   AllChrYCattle2Bison.sam|sort -k2,2n |less
###############################################################################
CM001061.2 0 HiC_scaffold_119 1074931 7604
CM001061.2 256 HiC_scaffold_551 3842 77
CM001061.2 256 HiC_scaffold_922 1 116
CM001061.2 256 HiC_scaffold_922 7399 137
CM001061.2 256 HiC_scaffold_922 7480 818
CM001061.2 256 HiC_scaffold_922 7480 822
###############################################################################


#Filter out only those that are X hits
awk '$1=="CM000206.6"' CattleToBison.sam >AllChrXCattle2Bison.sam
awk '{print $1,$2,$3,$4,length($6),length($10)}'   AllChrXCattle2Bison.sam|sort -k2,2n |less
###############################################################################
CM000206.6 16 HiC_scaffold_137 1247005 14069 150266161
CM000206.6 256 HiC_scaffold_119 50529089 501 1
CM000206.6 256 HiC_scaffold_119 50575237 618 1
CM000206.6 256 HiC_scaffold_138 20892533 141 1
CM000206.6 256 HiC_scaffold_2047 1 434 1
CM000206.6 272 HiC_scaffold_137 31997317 208 1
############################################################################
```

This was my assembly that was done to compare with phase genomics assembly.   My assembly was only used to help find the Y and X chromosome boundaries. 