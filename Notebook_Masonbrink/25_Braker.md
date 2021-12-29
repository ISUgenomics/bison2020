#  Need to run braker to develop a ab initio gene prediction
softlink required files
```
ln -s ../33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta
ln -s ../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam
ln -s ../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam.bai
```

### separate the bam files by strand -- outdated
```
/work/gif/remkv6/Olsen/Bison/21_Braker


ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
for f in ../19_Stringtie/*bam; do ln -s $f;done
for f in ../19_Stringtie/*bam.bai; do ln -s $f;done
for f in *bam; do echo "sh SeparateBamsByStrand.sh "$f;done >BamSeparator.sh
```

vi SeparateBamsByStrand.sh -- did not seem to be needed, running MergedRNA_sorted.bam
https://www.biostars.org/p/92935/
```

set -ue

# Get the bam file from the command line
DATA=$1

# Forward strand.
#
# 1. alignments of the second in pair if they map to the forward strand
# 2. alignments of the first in pair if they map to the reverse  strand
#
ml samtools
samtools view -b -f 128 -F 16 $DATA > fwd1.bam
samtools index fwd1.bam

samtools view -b -f 80 $DATA > fwd2.bam
samtools index fwd2.bam

#
# Combine alignments that originate on the forward strand.
#
samtools merge -f fwd.bam fwd1.bam fwd2.bam
samtools index fwd.bam

# Reverse strand
#
# 1. alignments of the second in pair if they map to the reverse strand
# 2. alignments of the first in pair if they map to the forward strand
#
samtools view -b -f 144 $DATA > rev1.bam
samtools index rev1.bam

samtools view -b -f 64 -F 16 $DATA > rev2.bam
samtools index rev2.bam

#
# Combine alignments that originate on the reverse strand.
#
samtools merge -f rev.bam rev1.bam rev2.bam
samtools index rev.bam

```



Copy augustus training parameters to config/species folder
```
cp -rf /work/gif/remkv6/Toth/04_Annotation/01_Bimpatiens/05_AlignHisat/01_braker/Augustus/ .
cd Augustus/config/species/
cp -rf /work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/07_RNAPolish/BisonbisonGenomeLong1RNA1/run_cetartiodactyla_odb10/augustus_output/retraining_parameters/BUSCO_BisonbisonGenomeLong1RNA1/ BisonBison


```

Get the genemark key
```
~/
wget http://topaz.gatech.edu/GeneMark/tmp/GMtool_IF4X6/gm_key_64.gz
gunzip gm_key_64.gz
mv gm_key_64 .gm_key
```


Split the bams by forward and reverse stranded libraries
```
sh SeparateBamsByStrand.sh MergedRNA_sorted.bam

#SeparateBamsByStrand.sh
###############################################################################
set -ue

# Get the bam file from the command line
DATA=$1

# Forward strand.
#
# 1. alignments of the second in pair if they map to the forward strand
# 2. alignments of the first in pair if they map to the reverse  strand
#
ml samtools
samtools view -b -f 128 -F 16 $DATA > ${DATA%.*}fwd1.bam
samtools index ${DATA%.*}fwd1.bam

samtools view -b -f 80 $DATA > ${DATA%.*}fwd2.bam
samtools index ${DATA%.*}fwd2.bam

#
# Combine alignments that originate on the forward strand.
#
samtools merge -f ${DATA%.*}fwd.bam ${DATA%.*}fwd1.bam ${DATA%.*}fwd2.bam
samtools index ${DATA%.*}fwd.bam

# Reverse strand
#
# 1. alignments of the second in pair if they map to the reverse strand
# 2. alignments of the first in pair if they map to the forward strand
#
samtools view -b -f 144 $DATA > ${DATA%.*}rev1.bam
samtools index ${DATA%.*}rev1.bam

samtools view -b -f 64 -F 16 $DATA > ${DATA%.*}rev2.bam
samtools index ${DATA%.*}rev2.bam

#
# Combine alignments that originate on the reverse strand.
#
samtools merge -f ${DATA%.*}rev.bam ${DATA%.*}rev1.bam ${DATA%.*}rev2.bam
samtools index ${DATA%.*}rev.bam
##############################################################################
```


Test braker -- updated 12/14/21  -- still fails on same step.  Revise and separate bam files by strand and sample. Interesting, the libraries do not appear to be stranded, though the ncbi sra record says Truseq RNAseq stranded protocol was used.
```
ml braker; braker.pl --species=BisonBison --genome=FixedRNAPolishedBisonGenome.fasta  --useexisting --overwrite  --bam=MergedRNA_sortedfwd.bam,MergedRNA_sortedrev.bam --AUGUSTUS_CONFIG_PATH=/work/gif/remkv6/Olsen/Bison/21_Braker/Augustus/config/ --stranded=+,-

```
### Try again fixing the augustus training to the proper genome
```
ml purge;ml braker; braker.pl --species=BisonBison --genome=FixedRNAPolishedBisonGenome.fasta  --verbosity=4 --useexisting --overwrite  --bam=MergedRNA_sorted.bam --AUGUSTUS_CONFIG_PATH=/work/gif/remkv6/Olsen/Bison/21_Braker/Augustus/config

```





/work/gif/remkv6/Toth/04_Annotation/02_Pdominula/03_Braker
git clone https://github.com/Gaius-Augustus/Augustus.git
cd Augustus;
cp -rf /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/augustus-3.3.2-rtcnsefyulxnfscwgpwi5tc7civqwvsq/bin/ .
cd scripts
cp -rf /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/braker-2.1.2-75wblifp2zieps5rf7tzp7ajcwvzo2oz/cfg/
cd ../config/species/
cp -rf /work/gif/remkv6/Toth/03_Busco/01_Revision/PdominulaGenome.FINAL.Busco/run_hymenoptera_odb10/augustus_output/retraining_parameters/BUSCO_PdominulaGenome.FINAL.Busco .


ln -s ../01_Repeatmodeler/SoftmaskedPdominulaGenome.FINAL.fasta

ml samtools; ml bamtools;ml genemark-et/4.38-63ipkx4;augustus/3.3.2-py3-openmpi3-gee2bjt;ml genemark-et/4.38-63ipkx4

#make sure to get the softmasked genome, waiting on that.
ml samtools; ml bamtools;ml genemark-et/4.38-63ipkx4;augustus/3.3.2-py3-openmpi3-gee2bjt;ml genemark-et/4.38-63ipkx4; ml braker/2.1.2-py3-openmpi3-75wblif;braker.pl --genome=SoftmaskedPdominulaGenome.FINAL.fasta --softmasking --species=BUSCO_PdominulaGenome.FINAL.Busco --bam=MergedRNA_sorted.bam  --AUGUSTUS_CONFIG_PATH=/work/gif/remkv6/Toth/04_Annotation/02_Pdominula/03_Braker/Augustus/config/ --overwrite --useexisting
