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

## contents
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



### Execute
```
# this executes, but may need to put directory in my path
/work/gif/remkv6/Olsen/Bison/18_RefShannon/01_JeezRunTheProgramAlready
for f in *?MergedRNA_sorted.sam; do echo "python3 RefShannon/RefShannon/refShannon.py --batch -i "$f" -g FixedRNAPolishedBisonGenome.fasta -O "${f%*}"Out -paired -N 36 --outputFasta -target "${f%.*}; done |sed 's/_/\t/13' |cut -f 1 >RefshannonRNAPol.sh




#/work/gif/remkv6/Olsen/Bison/18_RefShannon/01_JeezRunTheProgramAlready/RefShannon/RefShannon
#for f in ../../../*Merged.sam; do echo "python3 ./refShannon.py --batch -i "$f" -g ../../BisonbisonGenome.fasta -O "${f%*}"Out -paired -N 36 --outputFasta -target "${f%.*}; done |sed 's|../../../||3' |sed 's/Merged//3' >Refshannon.sh

```



### Combine
```
/work/gif/remkv6/Olsen/Bison/18_RefShannon/01_JeezRunTheProgramAlready

 cat  Chromosome_*Out/algo*/*fasta >../RefShannonTranscripts.fasta


how many transcripts?
grep -c ">" RefShannonTranscripts.fasta
4894133


bioawk -c fastx '{print $name,length($seq)}' RefShannonTranscripts.fasta|awk '$2>3000' |wc
  64769  129538 3544296



bioawk -c fastx '{print $name,length($seq)}' RefShannonTranscripts.fasta|awk '$2>3000' |cdbyank RefShannonTranscripts.fasta.cidx >FilteredRefshannonTranscripts.fasta
```

### Remap these transcripts, grab primary path.  refshannon gtf is hard to fix

```

gmap_build -d FixedRNAPolishedBisonBison -D /work/gif/remkv6/Olsen/Bison/18_RefShannon/01_JeezRunTheProgramAlready FixedRNAPolishedBisonGenome.fasta


echo "sh runGmap.sh FixedRNAPolishedBisonBison /work/gif/remkv6/Olsen/Bison/18_RefShannon FixedRNAPolishedBisonBison.fasta FilteredRefshannonTranscripts.fasta" >MapRefshannonGmap.sh

#12/22/21 left off here
#primary alignments only
/work/gif/remkv6/Olsen/Bison/22_mikado
grep -e "mrna1" -e "path1" ../18_RefShannon/BisonbisonGenome.FilteredRefshannonTranscripts.gff3 >PrimaryPathRefshannon.gff3

```
