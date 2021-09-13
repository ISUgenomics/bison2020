# Align cattle and elk protein alignments using genomethreader


### File structure
```
ln -s ../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta BisonbisonGenome.fa
ln -s ../../Elk/08_RenameAgain/01_Move2Box/FinalHighConfidenceGenes_proteins.fasta ElkProteins.fasta
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/002/263/795/GCF_002263795.1_ARS-UCD1.2/GCF_002263795.1_ARS-UCD1.2_translated_cds.faa.gz
gunzip GCF_002263795.1_ARS-UCD1.2_translated_cds.faa.gz
mv GCF_002263795.1_ARS-UCD1.2_translated_cds.faa BosTaurusProteins.fasta
```
### run genomethreader

Split the queries
```
fasta-splitter.pl --n-parts 30 BosTaurusProteins.fasta
fasta-splitter.pl --n-parts 10 ElkProteinsFormatted.fasta
```

Submit Bos Taurus alignment
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/BosTaurusProteins.fastadir


for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../../BisonbisonGenome.fa; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BisonbisonGenome.fa -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh
```

Submit Elk
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/ElkProteins.fastadir

for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../../BisonbisonGenome.fa; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BisonbisonGenome.fa -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh

```

Failed run, did not have enough wall time to get 66k proteins and 33k proteins
```
for f in *fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../../BisonbisonGenome.fa; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic BisonbisonGenome.fa -protein "$f" -gff3out -o "${f%.*}"aln -force";done  >gth.sh
```
