# Need to decide where to divide the Sex chromosomes in Bison

### Map bison to cattle -- no y chromosome
```
#/work/gif/remkv6/Olsen/Bison/04_Synteny/01_Cattle

ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/PGA_assembly.fasta
ln ../../../Elk/06_Synteny/02_BosTaurus/GCF_002263795.1_ARS-UCD1.2_genomic.fna

ml minimap2/2.2-py2-x2lyc3y; minimap2 -ax asm5 PGA_assembly.fasta GCF_002263795.1_ARS-UCD1.2_genomic.fna >CattleToBison.sam


```

### Map bison to red deer
```
#/work/gif/remkv6/Olsen/Bison/04_Synteny/02_Red_Deer

ln -s ../../../Elk/06_Synteny/01_RedDeer/GCA_002197005.1_CerEla1.0_genomic.fna
ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/PGA_assembly.fasta

echo "ml minimap2/2.2-py2-x2lyc3y; minimap2 -ax asm5 PGA_assembly.fasta GCA_002197005.1_CerEla1.0_genomic.fna >RedDeerToBison.sam" >minimap.sh


less RedDeerToBison.sam |awk '$1=="CM008042.1"' |cut -f 1-4 |sort -k4,4nr >ChrYOnly.sam

```

### Map bison to elk
```
#/work/gif/remkv6/Olsen/Bison/04_Synteny/03_Elk

ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/PGA_assembly.fasta
ln -s ../../../Elk/08_RenameAgain/01_Move2Box/CervusCanadensisGenome.fa

echo "ml minimap2/2.2-py2-x2lyc3y; minimap2 -ax asm5 PGA_assembly.fasta CervusCanadensisGenome.fa >ElkToBison.sam" >minimap.sh

```

### Map bison to water buffalo
```
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/003/121/395/GCF_003121395.1_ASM312139v1/GCF_003121395.1_ASM312139v1_genomic.fna.gz
ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/PGA_assembly.fasta

echo "ml minimap2/2.2-py2-x2lyc3y; minimap2 -ax asm5 PGA_assembly.fasta GCF_003121395.1_ASM312139v1_genomic.fna >ElkToBison.sam" >minimap.sh
```


### Map bison to Cattle assembly with a Y chromosome
```
/work/gif/remkv6/Olsen/Bison/04_Synteny/05_CattleWithY
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/003/205/GCA_000003205.6_Btau_5.0.1/GCA_000003205.6_Btau_5.0.1_genomic.fna.gz

ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/PGA_assembly.fasta

echo "ml minimap2/2.2-py2-x2lyc3y; minimap2 -ax asm5 PGA_assembly.fasta GCA_000003205.6_Btau_5.0.1_genomic.fna >CattleYToBison.sam" >minimap.sh

#Y chromosome mapping
awk '$1=="CM001061.2"' CattleYToBison.sam >AllChrYCattle2Bison.sam
awk '{print $1,$2,$3,$4,length($6)}'   AllChrYCattle2Bison.sam|sort -k2,2n |less
###############################################################################
CM001061.2 0 PGA_scaffold17__164_contigs__length_145951305 1138719 7735
CM001061.2 256 contig_4710__unscaffolded 31455 744
CM001061.2 256 contig_4710__unscaffolded 3460 250
CM001061.2 256 PGA_scaffold17__164_contigs__length_145951305 1452990 439
CM001061.2 256 PGA_scaffold17__164_contigs__length_145951305 1460512 169
CM001061.2 256 PGA_scaffold17__164_contigs__length_145951305 1469589 134
###############################################################################

#X chromosome mapping
awk '$1=="CM000206.6"' CattleYToBison.sam >AllChrXCattle2Bison.sam &
awk '{print $1,$2,$3,$4,length($6),length($10)}'   AllChrXCattle2Bison.sam|sort -k2,2n |less
##############################################################################
CM000206.6 16 PGA_scaffold17__164_contigs__length_145951305 113768872 14069 150266161
CM000206.6 256 PGA_scaffold17__164_contigs__length_145951305 51582782 618 1
CM000206.6 256 PGA_scaffold17__164_contigs__length_145951305 88573659 101 1
CM000206.6 256 PGA_scaffold17__164_contigs__length_145951305 89463756 141 1
CM000206.6 272 PGA_scaffold17__164_contigs__length_145951305 139263060 208 1
CM000206.6 272 PGA_scaffold17__164_contigs__length_145951305 51767314 548 1
##############################################################################


This places the border of the known X chromosome around 51 Mb on PGA_scaffold17, allocating ~31Mb to the Y chromosome.


```

All of this synteny was done on the genome with the X and Y merged. 
```
This is the current one to use 
/work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta


```
