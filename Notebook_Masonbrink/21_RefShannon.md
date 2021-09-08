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

#REFshannon wants sam files, not bam.  Convert.
for f in *bam; do echo "ml samtools; samtools view -h -o "${f%.*}".sam "$f;done >samtoolsConvert.sh
```


### Execute
```
# this executes, but may need to put directory in my path
/work/gif/remkv6/Olsen/Bison/18_RefShannon/RefShannon
 python RefShannon/refShannon.py

```
