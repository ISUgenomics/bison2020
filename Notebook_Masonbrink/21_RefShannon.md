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

for f in *bed; do echo "ml samtools; samtools view -h -L "$f" -o "${f%.*}"MergedRNA_sorted.sam MergedRNA_sorted.sam" ;done >part1Separate

```
ml samtools; samtools view -h -L Chromosome_01_pilon_1_155657842.bed -o Chromosome_01_pilon_1_155657842MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_02_pilon_1_136848925.bed -o Chromosome_02_pilon_1_136848925MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_03_pilon_1_126216586.bed -o Chromosome_03_pilon_1_126216586MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_04_pilon_1_120389452.bed -o Chromosome_04_pilon_1_120389452MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_05_pilon_1_119794471.bed -o Chromosome_05_pilon_1_119794471MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_06_pilon_1_118596956.bed -o Chromosome_06_pilon_1_118596956MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_07_pilon_1_113609070.bed -o Chromosome_07_pilon_1_113609070MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_08_pilon_1_111203299.bed -o Chromosome_08_pilon_1_111203299MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_09_pilon_1_106524749.bed -o Chromosome_09_pilon_1_106524749MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_10_pilon_1_106173494.bed -o Chromosome_10_pilon_1_106173494MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_11_pilon_1_102784890.bed -o Chromosome_11_pilon_1_102784890MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_12_pilon_1_89640767.bed -o Chromosome_12_pilon_1_89640767MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_13_pilon_1_84509187.bed -o Chromosome_13_pilon_1_84509187MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_14_pilon_1_84375670.bed -o Chromosome_14_pilon_1_84375670MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_15_pilon_1_84220240.bed -o Chromosome_15_pilon_1_84220240MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_16_pilon_1_80873769.bed -o Chromosome_16_pilon_1_80873769MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_17_pilon_1_72916293.bed -o Chromosome_17_pilon_1_72916293MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_18_pilon_1_71689982.bed -o Chromosome_18_pilon_1_71689982MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_19_pilon_1_71514042.bed -o Chromosome_19_pilon_1_71514042MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_20_pilon_1_68433971.bed -o Chromosome_20_pilon_1_68433971MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_21_pilon_1_65680031.bed -o Chromosome_21_pilon_1_65680031MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_22_pilon_1_62457046.bed -o Chromosome_22_pilon_1_62457046MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_23_pilon_1_61466127.bed -o Chromosome_23_pilon_1_61466127MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_24_pilon_1_60887887.bed -o Chromosome_24_pilon_1_60887887MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_25_pilon_1_50295090.bed -o Chromosome_25_pilon_1_50295090MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_26_pilon_1_51961207.bed -o Chromosome_26_pilon_1_51961207MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_27_pilon_1_49164689.bed -o Chromosome_27_pilon_1_49164689MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_28_pilon_1_45917052.bed -o Chromosome_28_pilon_1_45917052MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_29_pilon_1_42525049.bed -o Chromosome_29_pilon_1_42525049MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_X_pilon_1_120379254.bed -o Chromosome_X_pilon_1_120379254MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Chromosome_Y_pilon_1_31042173.bed -o Chromosome_Y_pilon_1_31042173MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_01_pilon_1_27393.bed -o Contig_01_pilon_1_27393MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_02_pilon_1_21951.bed -o Contig_02_pilon_1_21951MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_03_pilon_1_16356.bed -o Contig_03_pilon_1_16356MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_04_pilon_1_11003.bed -o Contig_04_pilon_1_11003MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_05_pilon_1_7477.bed -o Contig_05_pilon_1_7477MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_06_pilon_1_7180.bed -o Contig_06_pilon_1_7180MergedRNA_sorted.sam MergedRNA_sorted.sam
ml samtools; samtools view -h -L Contig_07_pilon_1_6253.bed -o Contig_07_pilon_1_6253MergedRNA_sorted.sam MergedRNA_sorted.sam
```
Once that is done I need to merge the sam files from the separate samples 12/10/21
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
