# Need to make a reference guided transcriptome with RefShannon

### Install
```
/work/gif/remkv6/Olsen/Bison/18_RefShannon/RefShannon
git clone https://github.com/shunfumao/RefShannon.git
cd RefShannon
pip install numpy --user
pip3 install numpy --user
pip install pathlib
python3 setup.py install --user
cd RefShannon
sed -i 's/\t/    /g' *.py

# an elif statement had a syntax error, so fix.
vi "/home/remkv6/.local/lib/python2.7/site-packages/RefShannon-0.0.1-py2.7.egg/RefShannon/path_decompose_sparse.py"

# documentation
https://github.com/shunfumao/RefShannon/tree/master/RefShannonManual
```

### File Structure
```
/work/gif/remkv6/Olsen/Bison/18_RefShannon/RefShannon

ln -s ../../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam
ln -s ../../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam.bai
ln -s ../../33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta
```
REFshannon wants sam files, not bam.  Convert.
```
for f in *bam; do echo "ml samtools; samtools view -h -o "${f%.*}".sam "$f;done >samtoolsConvert.sh
```
I also need to convert my fasta files and sam files to target specific for each contig

Create separate bed files for each contig
```
bioawk -c fastx '{print $name,1,length($seq)}' FixedRNAPolishedBisonGenome.fasta >BisonBisonGenomeCoords.bed

less BisonBisonGenomeCoords.bed |while read line; do echo "echo \""$line"\" > "$line;done |sed 's/ /_/6' |sed 's/ /_/6' |sed 's/$/.bed/g' |sed 's/ /\t/2' |sed 's/ /\t/2' >ExtractBeds.sh
```
Extract the separated fastas
```
ml bedtools2
for f in *bed; do ls $f;done |awk 'NR>1' |while read line; do bedtools getfasta -fi FixedRNAPolishedBisonGenome.fasta -fo ${line%.*}.fasta -bed $line; done
```
Extract the separated sam files
```

#create the basal part of the samtools script
for f in *bed; do echo "ml samtools; samtools view -h -L "$f" -o "${f%.*} ;done >part1Separate

#add input and output files -- waiting for sam conversion 12/9/21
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
/work/gif/remkv6/Olsen/Bison/18_RefShannon
```
This just creates the commands to create the commands that merge all these separate sam files
```
ls -1 Chromosome*sam Contig*sam >Sam.list

grep ">" BisonbisonGenome.fasta|awk '{print $1}' |sed 's/>//g' |sed 's/://g' |while read line ; do echo "grep \""$line"\" Sam.list |tr \"\\n\" \" \" |awk '{print \"ml samtools;samtools merge --threads 15  -O SAM "$line"Merged.sam \"\$0}'" ; done >mergeChromosomeSams.sh
```
vi mergeChromosomeSams.sh
```
grep "Chromosome_01" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_01Merged.sam"}'
grep "Chromosome_02" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_02Merged.sam"}'
grep "Chromosome_03" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_03Merged.sam"}'
grep "Chromosome_04" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_04Merged.sam"}'
grep "Chromosome_X" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_XMerged.sam"}'
grep "Chromosome_05" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_05Merged.sam"}'
grep "Chromosome_06" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_06Merged.sam"}'
grep "Chromosome_07" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_07Merged.sam"}'
grep "Chromosome_08" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_08Merged.sam"}'
grep "Chromosome_09" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_09Merged.sam"}'
grep "Chromosome_10" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_10Merged.sam"}'
grep "Chromosome_11" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_11Merged.sam"}'
grep "Chromosome_12" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_12Merged.sam"}'
grep "Chromosome_13" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_13Merged.sam"}'
grep "Chromosome_14" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_14Merged.sam"}'
grep "Chromosome_15" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_15Merged.sam"}'
grep "Chromosome_16" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_16Merged.sam"}'
grep "Chromosome_17" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_17Merged.sam"}'
grep "Chromosome_18" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_18Merged.sam"}'
grep "Chromosome_19" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_19Merged.sam"}'
grep "Chromosome_20" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_20Merged.sam"}'
grep "Chromosome_21" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_21Merged.sam"}'
grep "Chromosome_22" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_22Merged.sam"}'
grep "Chromosome_23" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_23Merged.sam"}'
grep "Chromosome_24" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_24Merged.sam"}'
grep "Chromosome_25" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_25Merged.sam"}'
grep "Chromosome_26" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_26Merged.sam"}'
grep "Chromosome_27" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_27Merged.sam"}'
grep "Chromosome_28" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_28Merged.sam"}'
grep "Chromosome_29" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_29Merged.sam"}'
grep "Chromosome_Y" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Chromosome_YMerged.sam"}'
grep "Contig_01" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_01Merged.sam"}'
grep "Contig_02" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_02Merged.sam"}'
grep "Contig_03" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_03Merged.sam"}'
grep "Contig_04" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_04Merged.sam"}'
grep "Contig_05" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_05Merged.sam"}'
grep "Contig_06" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_06Merged.sam"}'
grep "Contig_07" Sam.list |tr "\n" " " |awk '{print "ml samtools;samtools merge --threads 15  -O SAM "$0"> Contig_07Merged.sam"}'
```

```
sh mergeChromosomeSams.sh >MergeTheBams.sh
```
vi MergeTheBams.sh
```
ml samtools;samtools merge --threads 15 -f -O SAM Chromosome_01_1_158677798SRR1659047Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659048Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659049Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659050Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659051Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659052Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659053Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659054Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659055Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659056Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659057Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659058Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659059Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659060Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659061Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659062Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659063Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659064Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659065Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659066Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659067Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659068Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659069Aligned.sortedByCoord.out.sam Chromosome_01_1_158677798SRR1659070Aligned.sortedByCoord.out.sam > Chromosome_01Merged.sam
ml samtools;samtools merge --threads 15 -f -O SAM Chromosome_02_1_136981415SRR1659047Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659048Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659049Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659050Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659051Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659052Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659053Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659054Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659055Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659056Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659057Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659058Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659059Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659060Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659061Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659062Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659063Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659064Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659065Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659066Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659067Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659068Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659069Aligned.sortedByCoord.out.sam Chromosome_02_1_136981415SRR1659070Aligned.sortedByCoord.out.sam > Chromosome_02Merged.sam
...
```




### Execute
```
# this executes, but may need to put directory in my path
/work/gif/remkv6/Olsen/Bison/18_RefShannon/01_JeezRunTheProgramAlready
for f in ../*Merged.sam; do ln -s $f;done
ln -s ../BisonbisonGenome.fasta




/work/gif/remkv6/Olsen/Bison/18_RefShannon/01_JeezRunTheProgramAlready/RefShannon/RefShannon
for f in ../../../*Merged.sam; do echo "python3 ./refShannon.py --batch -i "$f" -g ../../BisonbisonGenome.fasta -O "${f%*}"Out -paired -N 36 --outputFasta -target "${f%.*}; done |sed 's|../../../||3' |sed 's/Merged//3' >Refshannon.sh


```



### Combine
```
/work/gif/remkv6/Olsen/Bison/18_RefShannon

cat Chromosome_*Merged.samOut/algo*/*fasta >Refshannon.fasta

how many transcripts?
grep ">" Refshannon.fasta |wc
4506828 9737008 305152306


bioawk -c fastx '{print $name,length($seq)}' Refshannon.fasta|awk '$2>3000' |wc
  70023  140046 3385927


bioawk -c fastx '{print $name,length($seq)}' Refshannon.fasta|awk '$2>3000' |cdbyank Refshannon.fasta.cidx >FilteredRefshannonTranscripts.fasta
```

### Remap these transcripts, grab primary path.  refshannon gtf is hard to fix

```

gmap_build -d BisonbisonGenome  -D /work/gif/remkv6/Olsen/Bison/18_RefShannon BisonbisonGenome.fasta

echo "sh runGmap.sh BisonbisonGenome /work/gif/remkv6/Olsen/Bison/18_RefShannon BisonbisonGenome.fasta FilteredRefshannonTranscripts.fasta" >MapRefshannonGmap.sh


#primary alignments only
/work/gif/remkv6/Olsen/Bison/22_mikado
grep -e "mrna1" -e "path1" ../18_RefShannon/BisonbisonGenome.FilteredRefshannonTranscripts.gff3 >PrimaryPathRefshannon.gff3
```
