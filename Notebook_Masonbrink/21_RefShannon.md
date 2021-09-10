# Need to make a reference guided transcriptome with RefShannon

### Install
```
/work/gif/remkv6/Olsen/Bison/18_RefShannon/RefShannon
git clone https://github.com/shunfumao/RefShannon.git
cd RefShannon
python setup.py install --user
# documentation
https://github.com/shunfumao/RefShannon/tree/master/RefShannonManual
```

### File Structure
```
/work/gif/remkv6/Olsen/Bison/18_RefShannon/RefShannon

for f in ../15_AlignRNAseq/*bam; do ln -s $f;done
ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
```
REFshannon wants sam files, not bam.  Convert.
```
for f in *bam; do echo "ml samtools; samtools view -h -o "${f%.*}".sam "$f;done >samtoolsConvert.sh
```
I also need to convert my fasta files and sam files to target specific for each contig

Create separate bed files for each contig
```
bioawk -c fastx '{print $name,1,length($seq)}' BisonbisonGenome.fasta >BisonBisonGenomeCoords.bed

less BisonBisonGenomeCoords.bed |while read line; do echo "echo \""$line"\" > "$line;done |sed 's/ /_/6' |sed 's/ /_/6' |sed 's/$/.bed/g' |sed 's/ /\t/2' |sed 's/ /\t/2' >ExtractBeds.sh
```
Extract the separated fastas
```
ml bedtools2
for f in *bed; do ls $f;done |awk 'NR>1' |while read line; do bedtools getfasta -fi BisonbisonGenome.fasta -fo ${line%.*}.fasta -bed $line; done
```
Extract the separated sam files
```

#create the basal part of the samtools script
for f in *bed; do echo "ml samtools; samtools view -h -L "$f" -o "${f%.*} ;done >part1Separate

#add input and output files
ls -1 *sam |while read line; do echo "sed 's/$/"$line" "$line"/g' part1Separate >>AllSamSeparations.sh" ; done >compilesamtoolsextracts.sh
sh compilesamtoolsextracts.sh
```
partial contents of AllSamSeparations.sh
```
ml samtools; samtools view -h -L Chromosome_01_1_158677798.bed -o Chromosome_01_1_158677798SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_02_1_136981415.bed -o Chromosome_02_1_136981415SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_03_1_126235408.bed -o Chromosome_03_1_126235408SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_04_1_120514051.bed -o Chromosome_04_1_120514051SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_05_1_119906478.bed -o Chromosome_05_1_119906478SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_06_1_118687993.bed -o Chromosome_06_1_118687993SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_07_1_113704451.bed -o Chromosome_07_1_113704451SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_08_1_111315593.bed -o Chromosome_08_1_111315593SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_09_1_106643488.bed -o Chromosome_09_1_106643488SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_10_1_106260314.bed -o Chromosome_10_1_106260314SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_11_1_102898069.bed -o Chromosome_11_1_102898069SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_12_1_89698773.bed -o Chromosome_12_1_89698773SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_13_1_84519474.bed -o Chromosome_13_1_84519474SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_14_1_84472242.bed -o Chromosome_14_1_84472242SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_15_1_84298642.bed -o Chromosome_15_1_84298642SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_16_1_80962018.bed -o Chromosome_16_1_80962018SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
ml samtools; samtools view -h -L Chromosome_17_1_72983808.bed -o Chromosome_17_1_72983808SRR1659047Aligned.sortedByCoord.out.sam SRR1659047Aligned.sortedByCoord.out.sam
...
```
Once that is done I need to merge the sam files from the separate samples
```

```



### Execute
```
# this executes, but may need to put directory in my path
/work/gif/remkv6/Olsen/Bison/18_RefShannon/RefShannon
 python RefShannon/refShannon.py

```
