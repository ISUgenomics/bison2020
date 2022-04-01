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
sed 's/=/=A/g' ElkProteinsFormattedAddStop.part-01aln >A.gff
sed 's/=/=B/g' ElkProteinsFormattedAddStop.part-02aln >B.gff
sed 's/=/=C/g' ElkProteinsFormattedAddStop.part-03aln >C.gff
sed 's/=/=D/g' ElkProteinsFormattedAddStop.part-04aln >D.gff
sed 's/=/=E/g' ElkProteinsFormattedAddStop.part-05aln >E.gff
sed 's/=/=F/g' ElkProteinsFormattedAddStop.part-06aln >F.gff
sed 's/=/=G/g' ElkProteinsFormattedAddStop.part-07aln >G.gff
sed 's/=/=H/g' ElkProteinsFormattedAddStop.part-08aln >H.gff
sed 's/=/=I/g' ElkProteinsFormattedAddStop.part-09aln >I.gff
sed 's/=/=J/g' ElkProteinsFormattedAddStop.part-10aln >J.gff
cat *gff |awk 'substr($1,1,1)!="#"' >ElkGthreader.gff
```

Need to do the same for Bos taurus protein alignments
```
/work/gif/remkv6/Olsen/Bison/14_AlignRelatedSpecies/BosTaurusProteins.fastadir

sed 's/=/=A/g'  BosTaurusProteinsAddStop.part-01.fastadir/BosTaurusProteinsAddStop.part-01aln   >BosTaurusProteins.part-01RENAMED.aln
sed 's/=/=B/g'  BosTaurusProteinsAddStop.part-02.fastadir/BosTaurusProteinsAddStop.part-02aln   >BosTaurusProteins.part-02RENAMED.aln
sed 's/=/=C/g'  BosTaurusProteinsAddStop.part-03.fastadir/BosTaurusProteinsAddStop.part-03aln   >BosTaurusProteins.part-03RENAMED.aln
sed 's/=/=D/g'  BosTaurusProteinsAddStop.part-04.fastadir/BosTaurusProteinsAddStop.part-04aln   >BosTaurusProteins.part-04RENAMED.aln
sed 's/=/=E/g'  BosTaurusProteinsAddStop.part-05.fastadir/BosTaurusProteinsAddStop.part-05aln   >BosTaurusProteins.part-05RENAMED.aln
sed 's/=/=F/g'  BosTaurusProteinsAddStop.part-06.fastadir/BosTaurusProteinsAddStop.part-06aln   >BosTaurusProteins.part-06RENAMED.aln
sed 's/=/=G/g'  BosTaurusProteinsAddStop.part-07.fastadir/BosTaurusProteinsAddStop.part-07aln   >BosTaurusProteins.part-07RENAMED.aln
sed 's/=/=H/g'  BosTaurusProteinsAddStop.part-08.fastadir/BosTaurusProteinsAddStop.part-08aln   >BosTaurusProteins.part-08RENAMED.aln
sed 's/=/=I/g'  BosTaurusProteinsAddStop.part-09.fastadir/BosTaurusProteinsAddStop.part-09aln   >BosTaurusProteins.part-09RENAMED.aln
sed 's/=/=J/g'  BosTaurusProteinsAddStop.part-10.fastadir/BosTaurusProteinsAddStop.part-10aln   >BosTaurusProteins.part-10RENAMED.aln
sed 's/=/=K/g'  BosTaurusProteinsAddStop.part-11.fastadir/BosTaurusProteinsAddStop.part-11aln   >BosTaurusProteins.part-11RENAMED.aln
sed 's/=/=L/g'  BosTaurusProteinsAddStop.part-12.fastadir/BosTaurusProteinsAddStop.part-12aln   >BosTaurusProteins.part-12RENAMED.aln
sed 's/=/=M/g'  BosTaurusProteinsAddStop.part-13.fastadir/BosTaurusProteinsAddStop.part-13aln   >BosTaurusProteins.part-13RENAMED.aln
sed 's/=/=N/g'  BosTaurusProteinsAddStop.part-14.fastadir/BosTaurusProteinsAddStop.part-14aln   >BosTaurusProteins.part-14RENAMED.aln
sed 's/=/=O/g'  BosTaurusProteinsAddStop.part-15.fastadir/BosTaurusProteinsAddStop.part-15aln   >BosTaurusProteins.part-15RENAMED.aln
sed 's/=/=P/g'  BosTaurusProteinsAddStop.part-16.fastadir/BosTaurusProteinsAddStop.part-16aln   >BosTaurusProteins.part-16RENAMED.aln
sed 's/=/=Q/g'  BosTaurusProteinsAddStop.part-17.fastadir/BosTaurusProteinsAddStop.part-17aln   >BosTaurusProteins.part-17RENAMED.aln
sed 's/=/=R/g'  BosTaurusProteinsAddStop.part-18.fastadir/BosTaurusProteinsAddStop.part-18aln   >BosTaurusProteins.part-18RENAMED.aln
sed 's/=/=S/g'  BosTaurusProteinsAddStop.part-19.fastadir/BosTaurusProteinsAddStop.part-19aln   >BosTaurusProteins.part-19RENAMED.aln
sed 's/=/=T/g'  BosTaurusProteinsAddStop.part-20.fastadir/BosTaurusProteinsAddStop.part-20aln   >BosTaurusProteins.part-20RENAMED.aln
sed 's/=/=U/g'  BosTaurusProteinsAddStop.part-21.fastadir/BosTaurusProteinsAddStop.part-21aln   >BosTaurusProteins.part-21RENAMED.aln
sed 's/=/=V/g'  BosTaurusProteinsAddStop.part-22.fastadir/BosTaurusProteinsAddStop.part-22aln   >BosTaurusProteins.part-22RENAMED.aln
sed 's/=/=W/g'  BosTaurusProteinsAddStop.part-23.fastadir/BosTaurusProteinsAddStop.part-23aln   >BosTaurusProteins.part-23RENAMED.aln
sed 's/=/=Y/g'  BosTaurusProteinsAddStop.part-24.fastadir/BosTaurusProteinsAddStop.part-24aln   >BosTaurusProteins.part-24RENAMED.aln
sed 's/=/=X/g'  BosTaurusProteinsAddStop.part-25.fastadir/BosTaurusProteinsAddStop.part-25aln   >BosTaurusProteins.part-25RENAMED.aln
sed 's/=/=Z/g'  BosTaurusProteinsAddStop.part-26.fastadir/BosTaurusProteinsAddStop.part-26aln   >BosTaurusProteins.part-26RENAMED.aln
sed 's/=/=AA/g' BosTaurusProteinsAddStop.part-27.fastadir/BosTaurusProteinsAddStop.part-27aln   >BosTaurusProteins.part-27RENAMED.aln
sed 's/=/=BB/g' BosTaurusProteinsAddStop.part-28.fastadir/BosTaurusProteinsAddStop.part-28aln   >BosTaurusProteins.part-28RENAMED.aln
sed 's/=/=CC/g' BosTaurusProteinsAddStop.part-29.fastadir/BosTaurusProteinsAddStop.part-29aln   >BosTaurusProteins.part-29RENAMED.aln
sed 's/=/=DD/g' BosTaurusProteinsAddStop.part-30.fastadir/BosTaurusProteinsAddStop.part-30aln   >BosTaurusProteins.part-30RENAMED.aln
cat *aln |awk 'substr($1,1,1)!="#"' >BosTaurusGthreader.gff
```


### NCBI Bison genome with cattle annotation liftover
```
sed 's/=/=A/g' NCBIBisonAddStop.part-01.fastadir/NCBIBisonAddStop.part-01aln >NCBIBisonAddStop.part-01.fastadir/NCBIBisonAddStop.gff
sed 's/=/=B/g' NCBIBisonAddStop.part-02.fastadir/NCBIBisonAddStop.part-02aln >NCBIBisonAddStop.part-02.fastadir/NCBIBisonAddStop.gff
sed 's/=/=C/g' NCBIBisonAddStop.part-03.fastadir/NCBIBisonAddStop.part-03aln >NCBIBisonAddStop.part-03.fastadir/NCBIBisonAddStop.gff
sed 's/=/=D/g' NCBIBisonAddStop.part-04.fastadir/NCBIBisonAddStop.part-04aln >NCBIBisonAddStop.part-04.fastadir/NCBIBisonAddStop.gff
sed 's/=/=E/g' NCBIBisonAddStop.part-05.fastadir/NCBIBisonAddStop.part-05aln >NCBIBisonAddStop.part-05.fastadir/NCBIBisonAddStop.gff
sed 's/=/=F/g' NCBIBisonAddStop.part-06.fastadir/NCBIBisonAddStop.part-06aln >NCBIBisonAddStop.part-06.fastadir/NCBIBisonAddStop.gff
sed 's/=/=G/g' NCBIBisonAddStop.part-07.fastadir/NCBIBisonAddStop.part-07aln >NCBIBisonAddStop.part-07.fastadir/NCBIBisonAddStop.gff
sed 's/=/=H/g' NCBIBisonAddStop.part-08.fastadir/NCBIBisonAddStop.part-08aln >NCBIBisonAddStop.part-08.fastadir/NCBIBisonAddStop.gff
sed 's/=/=I/g' NCBIBisonAddStop.part-09.fastadir/NCBIBisonAddStop.part-09aln >NCBIBisonAddStop.part-09.fastadir/NCBIBisonAddStop.gff
sed 's/=/=J/g' NCBIBisonAddStop.part-10.fastadir/NCBIBisonAddStop.part-10aln >NCBIBisonAddStop.part-10.fastadir/NCBIBisonAddStop.gff
cat *dir/*gff >NCBI_Bison.gff
```
