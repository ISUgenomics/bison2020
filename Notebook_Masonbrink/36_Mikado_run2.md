
# mikado on busco fixed genome


### Realign rnaseq to busco fixed genome
```
/work/gif/remkv6/Olsen/Bison/34_RealignRNA_toRNAPolishWithHisat

for f in ../33_RealignRNA_toRNAPolish/*fastq.gz; do ln -s $f;done

ln -s ../35_FixedBuscosGenomethreader/BuscoFixedChrs.fasta
cp ../../../Toth/04_Annotation/01_Bimpatiens/05_AlignHisat/runPilon.sh .

hisat2-build BuscoFixedChrs.fasta  BuscoFixedChrs

paste <(ls -1 *_1.fastq.gz) <(ls -1 *_2.fastq.gz) |tr "\t" " " |while read line; do echo "sh runPilon.sh BuscoFixedChrs.fasta "$line; done >HisatAlign.sh

```


### run portcullis with new RNAseq alignments
```

```

### Mikado rerun with genomethreader alignments, busco training, and gmap of previous mikado genes (path1)
```
/work/gif/remkv6/Olsen/Bison/37_Mikado_run2
cp ../22_mikado/mammalian.yaml .
cp ../22_mikado/MammalianUniprot.fast* .
cp ../22_mikado/list.txt .
cp ../22_mikado/mikado_0.sub .


#gmap gff
ln -s ../36_GmapBison/BUSCOFixedChrs.Collapsedmikadoloci.transcripts.gff3

#genomethreader of mikado, ancestral and all 220k uniprot proteins
ln -s ../35_FixedBuscosGenomethreader/Final_GTresults.gff3

```
