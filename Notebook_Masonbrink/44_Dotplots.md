# Create dotplots of synteny between bison and related species/assemblies

### Data files

```bash
/work/gif/remkv6/Olsen/Bison/36_GmapBison/BuscoFixedChrs.fasta

# Bison chromosomal assembly downloaded from NCBI
GCA_018282365.1_ARS-UCSC_bison1.0_genomic.fna

# My assembly
cp /work/gif/remkv6/Olsen/Bison/36_GmapBison/BuscoFixedChrs.fasta .

#CATTLE
cp /work/gif/remkv6/Olsen/Bison/31_Dotplots/GCF_002263795.1_ARS-UCD1.2_genomic.fna  .

Rocky Mountain Elk
cp /work/gif/remkv6/Olsen/Elk/10_PortsFromCondo/CervusCanadensisGenomeSoftmasked.fa .
```

### Install dotplotly

```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/dotPlotly

ml miniconda3
conda create -n dotplotly
source activate dotplotly
ml r/3.6.3-py3-sxv6dw3
R
install.packages(c("optparse", "ggplot2", "plotly"))
ml gcc/7.3.0-xegsmw4
git clone https://github.com/tpoorten/dotPlotly.git


ml gcc/8.5.0-vgowph4
ml miniconda3
source activate dotplotly
```

### Mapping and Dotplots
```bash
for f in *; do echo "sh runMinimap.sh BuscoFixedChrs.fasta "$f;done >Mapping.sh
#runMinimap.sh
##############################################################################
#!/bin/bash
query=$1
target=$2
outname="${query%.*}_${target%.*}_minimap2.paf"
module load minimap2
minimap2 -x asm5 -t 36 $target $query > ${outname}
##############################################################################

for f in ../*paf; do ln $f;done
for f in *paf; do echo "./pafCoordsDotPlotly.R -i "$f" -o "${f%.*}".plot " ;done >plot.sh
```


# These are old figures
### My Bison to F1 Bison hybrid

![My Bison to F1 Bison hybrid](./Assets/MyBison2NCBIBison.png)

### My Bison to Cervus canadensis
![My Bison to Cervus canadensis](./Assets/MyBison2Elk.png)

### My Bison to Cattle
![My Bison to Cattle](./Assets/MyBison2Cattle.png)



### Add recent bison genome assemblies for comparison

**Stroupe 2021**
```
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/01_StroupeBison

wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/SF/YB/JASFYB01/JASFYB01.1.fsa_nt.gz &
wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/SF/YB/JASFYB01/JASFYB01.2.fsa_nt.gz &
wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/SF/YB/JASFYB01/JASFYB01.3.fsa_nt.gz &
wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/SF/YB/JASFYB01/JASFYB01.4.fsa_nt.gz &
wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/SF/YB/JASFYB01/JASFYB01.5.fsa_nt.gz &
wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/SF/YB/JASFYB01/JASFYB01.6.fsa_nt.gz &

for f in *gz; do gunzip $f;done
cat JASFYB* >StroupeBison.fasta
ml cdbfasta; cdbfasta StroupeBison.fasta
grep ">" StroupeBison.fasta| head -n 30 |awk '{print $1}' |sed 's/>//g' |cdbyank StroupeBison.fasta.cidx |sed 's/JASFYB.*chromosome //g'  |sed 's/\,.*sequence//g' |sed 's/>/>STR_/g' >RenamedStroupeBison.fasta

ln -s ../runMinimap.sh
ln -s ../BuscoFixedChrs.fasta

sh runMinimap.sh BuscoFixedChrs.fasta RenamedStroupeBison.fasta
cp -rf ../dotplotly .
cd dotplotly
ln -s 
for f in *paf; do echo "./pafCoordsDotPlotly.R -i "$f" -o "${f%.*}".plot -l" ;done 

Note I modified the paf script to create diagonal x axis labels

```

**Oppenheimer 2023**
```
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/02_OppenheimerBison

 wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/EQ/BK/JAEQBK01/JAEQBK01.1.fsa_nt.gz &
 wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/EQ/BK/JAEQBK01/JAEQBK01.2.fsa_nt.gz &
 wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/EQ/BK/JAEQBK01/JAEQBK01.3.fsa_nt.gz &
 wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/EQ/BK/JAEQBK01/JAEQBK01.4.fsa_nt.gz &
 wget https://sra-download.ncbi.nlm.nih.gov/traces/wgs05/wgs_aux/JA/EQ/BK/JAEQBK01/JAEQBK01.5.fsa_nt.gz &

for f in *gz; do gunzip $f;done
cat JAEQB* >OppenheimerBison.fasta
ml cdbfasta; cdbfasta OppenheimerBison.fasta
grep ">" OppenheimerBison.fasta| head -n 30 |awk '{print $1}' |sed 's/>//g' |cdbyank OppenheimerBison.fasta.cidx |sed -e 's/JAEQBK.*chromosome //g'  -e  's/\,.*sequence//g' -e 's/>/>Opp_/g' >RenamedOppenheimerBison.fasta

ln -s ../runMinimap.sh
ln -s ../BuscoFixedChrs.fasta


sh runMinimap.sh BuscoFixedChrs.fasta RenamedOppenheimerBison.fasta

less BuscoFixedChrs_RenamedOppenheimerBison_minimap2.paf |sed 's/^Chromosome/Bison/1' |sed 's/_pilon//g' |awk '$2>1000000 && $7>1000000' >ReformattedBison2Oppenheimer.paf

./pafCoordsDotPlotly.R -i ReformattedBison2Oppenheimer.paf -o ReformattedBison2Oppenheimer.plot -m 10000 -q 20000
```


### Bison to Rocky Mountain Elk and Bison to Cattle

```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/03_Elk

ln -s ../02_OppenheimerBison/BuscoFixedChrs.fasta
ln -s ../02_OppenheimerBison/runMinimap.sh
ln -s /work/gif4/gif/remkv6/Olsen/Elk/10_PortsFromCondo/CervusCanadensisGenomeSoftmasked.fa
ln -s ../../09_DuplicationInvestigation/CattleGenome.fasta


sh runMinimap.sh BuscoFixedChrs.fasta CervusCanadensisGenomeSoftmasked.fa
sed 's/^Chromosome/Bison/1' BuscoFixedChrs_CervusCanadensisGenomeSoftmasked_minimap2.paf |sed 's/_pilon//g' |sed 's/Chromosome/Elk/g' |awk '$2>1000000 && $7>1000000' >BisontoElk.paf

sh runMinimap.sh BuscoFixedChrs.fasta CattleGenome.fasta

ml micromamba; micromamba activate dotplotly; ml r-covr

```

### Bison to Bos taurus
```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/03_Elk

ln -s ../../09_DuplicationInvestigation/CattleGenome.fasta

less BuscoFixedChrs_CattleGenome_minimap2.paf |sed 's/^Chromosome/Bison/1' |sed 's/_pilon//g' |awk '$2>1000000 && $7>1000000' >FilteredRenamedBison2Bos.paf



for f in *paf; do echo "./pafCoordsDotPlotly.R -i "$f" -o "${f%.*}".plot -l" ;done 

```