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
```
