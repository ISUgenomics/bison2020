# Align cattle and elk protein alignments using genomethreader


### File structure
```
#my RNA polished bison genome
ln -s ../33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta

#my published elk annotation
ln -s ../../Elk/08_RenameAgain/01_Move2Box/FinalHighConfidenceGenes_proteins.fasta ElkProteins.fasta

#ncbi bison annotation for another bison genome
ln -s ../26_ncbibisonBusco/GCF_000754665.1_Bison_UMD1.0_protein.faa

#cattle annotation
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/002/263/795/GCF_002263795.1_ARS-UCD1.2/GCF_002263795.1_ARS-UCD1.2_translated_cds.faa.gz
gunzip GCF_002263795.1_ARS-UCD1.2_translated_cds.faa.gz
mv GCF_002263795.1_ARS-UCD1.2_translated_cds.faa BosTaurusProteins.fasta
```
### run genomethreader

Transform proteins to add stop amino acids for better gth prediction
```
ml genometools/1.5.9-py2-awelg6n
gt seqtransform -addstopaminos BosTaurusProteins.fasta >BosTaurusProteinsAddStop.fasta
gt seqtransform -addstopaminos ElkProteinsFormatted.fasta >ElkProteinsFormattedAddStop.fasta
gt seqtransform -addstopaminos GCF_000754665.1_Bison_UMD1.0_protein.faa >NCBIBisonAddStop.fasta
```
Split the queries
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies

for f in *AddStop.fasta; do mkdir  ${f%.*}dir;cd ${f%.*}dir ; ln -s ../$f;cd .. ;done
cd BosTaurusProteinsAddStopdir
~/common_scripts/fasta-splitter.pl --n-parts 30 BosTaurusProteinsAddStop.fasta
cd ../ElkProteinsFormattedAddStopdir
~/common_scripts/fasta-splitter.pl --n-parts 10 ElkProteinsFormattedAddStop.fasta
cd ../NCBIBisonAddStopdir
~/common_scripts/fasta-splitter.pl --n-parts 10 NCBIBisonAddStop.fasta
```

Submit Bos Taurus alignment
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/BosTaurusProteinsAddStopdir

for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../../FixedRNAPolishedBisonGenome.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic FixedRNAPolishedBisonGenome.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh
```

Submit Elk
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/ElkProteinsFormattedAddStopdir

for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../../FixedRNAPolishedBisonGenome.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic FixedRNAPolishedBisonGenome.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh

```
Submit NCBI Bison
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/NCBIBisonAddStopdir

for f in *part*fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../../FixedRNAPolishedBisonGenome.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic FixedRNAPolishedBisonGenome.fasta -protein "$f" -gff3out -o "${f%.*}"aln -force -skipalignmentout";done  >gth.sh
```

12/30/21 -- waiting for alignments to finish
Need to combine elk alignments so that they do not have redundant mrna/gene names throughout.
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/ElkProteins.fastadir
sed 's/=/=A/g' ElkProteinsFormatted.part-01aln >A.gff
sed 's/=/=B/g' ElkProteinsFormatted.part-02aln >B.gff
sed 's/=/=C/g' ElkProteinsFormatted.part-03aln >C.gff
sed 's/=/=D/g' ElkProteinsFormatted.part-04aln >D.gff
sed 's/=/=E/g' ElkProteinsFormatted.part-05aln >E.gff
sed 's/=/=F/g' ElkProteinsFormatted.part-06aln >F.gff
sed 's/=/=G/g' ElkProteinsFormatted.part-07aln >G.gff
sed 's/=/=H/g' ElkProteinsFormatted.part-08aln >H.gff
sed 's/=/=I/g' ElkProteinsFormatted.part-09aln >I.gff
sed 's/=/=J/g' ElkProteinsFormatted.part-10aln >J.gff
cat *gff |awk 'substr($1,1,1)!="#"' >ElkGthreader.gff
```

Need to do the same for Bos taurus protein alignments
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/BosTaurusProteins.fastadir

sed 's/=/=A/g'  BosTaurusProteins.part-01.fastadir/BosTaurusProteins.part-01aln   >BosTaurusProteins.part-01RENAMED.aln
sed 's/=/=B/g'  BosTaurusProteins.part-02.fastadir/BosTaurusProteins.part-02aln   >BosTaurusProteins.part-02RENAMED.aln
sed 's/=/=C/g'  BosTaurusProteins.part-03.fastadir/BosTaurusProteins.part-03aln   >BosTaurusProteins.part-03RENAMED.aln
sed 's/=/=D/g'  BosTaurusProteins.part-04.fastadir/BosTaurusProteins.part-04aln   >BosTaurusProteins.part-04RENAMED.aln
sed 's/=/=E/g'  BosTaurusProteins.part-05.fastadir/BosTaurusProteins.part-05aln   >BosTaurusProteins.part-05RENAMED.aln
sed 's/=/=F/g'  BosTaurusProteins.part-06.fastadir/BosTaurusProteins.part-06aln   >BosTaurusProteins.part-06RENAMED.aln
sed 's/=/=G/g'  BosTaurusProteins.part-07.fastadir/BosTaurusProteins.part-07aln   >BosTaurusProteins.part-07RENAMED.aln
sed 's/=/=H/g'  BosTaurusProteins.part-08.fastadir/BosTaurusProteins.part-08aln   >BosTaurusProteins.part-08RENAMED.aln
sed 's/=/=I/g'  BosTaurusProteins.part-09.fastadir/BosTaurusProteins.part-09aln   >BosTaurusProteins.part-09RENAMED.aln
sed 's/=/=J/g'  BosTaurusProteins.part-10.fastadir/BosTaurusProteins.part-10aln   >BosTaurusProteins.part-10RENAMED.aln
sed 's/=/=K/g'  BosTaurusProteins.part-11.fastadir/BosTaurusProteins.part-11aln   >BosTaurusProteins.part-11RENAMED.aln
sed 's/=/=L/g'  BosTaurusProteins.part-12.fastadir/BosTaurusProteins.part-12aln   >BosTaurusProteins.part-12RENAMED.aln
sed 's/=/=M/g'  BosTaurusProteins.part-13.fastadir/BosTaurusProteins.part-13aln   >BosTaurusProteins.part-13RENAMED.aln
sed 's/=/=N/g'  BosTaurusProteins.part-14.fastadir/BosTaurusProteins.part-14aln   >BosTaurusProteins.part-14RENAMED.aln
sed 's/=/=O/g'  BosTaurusProteins.part-15.fastadir/BosTaurusProteins.part-15aln   >BosTaurusProteins.part-15RENAMED.aln
sed 's/=/=P/g'  BosTaurusProteins.part-16.fastadir/BosTaurusProteins.part-16aln   >BosTaurusProteins.part-16RENAMED.aln
sed 's/=/=Q/g'  BosTaurusProteins.part-17.fastadir/BosTaurusProteins.part-17aln   >BosTaurusProteins.part-17RENAMED.aln
sed 's/=/=R/g'  BosTaurusProteins.part-18.fastadir/BosTaurusProteins.part-18aln   >BosTaurusProteins.part-18RENAMED.aln
sed 's/=/=S/g'  BosTaurusProteins.part-19.fastadir/BosTaurusProteins.part-19aln   >BosTaurusProteins.part-19RENAMED.aln
sed 's/=/=T/g'  BosTaurusProteins.part-20.fastadir/BosTaurusProteins.part-20aln   >BosTaurusProteins.part-20RENAMED.aln
sed 's/=/=U/g'  BosTaurusProteins.part-21.fastadir/BosTaurusProteins.part-21aln   >BosTaurusProteins.part-21RENAMED.aln
sed 's/=/=V/g'  BosTaurusProteins.part-22.fastadir/BosTaurusProteins.part-22aln   >BosTaurusProteins.part-22RENAMED.aln
sed 's/=/=W/g'  BosTaurusProteins.part-23.fastadir/BosTaurusProteins.part-23aln   >BosTaurusProteins.part-23RENAMED.aln
sed 's/=/=Y/g'  BosTaurusProteins.part-24.fastadir/BosTaurusProteins.part-24aln   >BosTaurusProteins.part-24RENAMED.aln
sed 's/=/=X/g'  BosTaurusProteins.part-25.fastadir/BosTaurusProteins.part-25aln   >BosTaurusProteins.part-25RENAMED.aln
sed 's/=/=Z/g'  BosTaurusProteins.part-26.fastadir/BosTaurusProteins.part-26aln   >BosTaurusProteins.part-26RENAMED.aln
sed 's/=/=AA/g' BosTaurusProteins.part-27.fastadir/BosTaurusProteins.part-27aln   >BosTaurusProteins.part-27RENAMED.aln
sed 's/=/=BB/g' BosTaurusProteins.part-28.fastadir/BosTaurusProteins.part-28aln   >BosTaurusProteins.part-28RENAMED.aln
sed 's/=/=CC/g' BosTaurusProteins.part-29.fastadir/BosTaurusProteins.part-29aln   >BosTaurusProteins.part-29RENAMED.aln
sed 's/=/=DD/g' BosTaurusProteins.part-30.fastadir/BosTaurusProteins.part-30aln   >BosTaurusProteins.part-30RENAMED.aln
cat *aln |awk 'substr($1,1,1)!="#"' >BosTaurusGthreader.gff
```
