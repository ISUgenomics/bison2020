#  Need to run braker to develop a in

### separate the bam files by strand
```
/work/gif/remkv6/Olsen/Bison/21_Braker

ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
for f in ../19_Stringtie/*bam; do ln -s $f;done
for f in ../19_Stringtie/*bam.bai; do ln -s $f;done
for f in *bam; do echo "sh SeparateBamsByStrand.sh "$f;done >BamSeparator.sh
```

vi SeparateBamsByStrand.sh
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
