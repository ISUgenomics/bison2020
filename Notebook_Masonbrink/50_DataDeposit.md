# Deposit Bison genome, annotation, nanopore, and hiC


**Nanopore Locations**
```
/work/gif5/archiveNova/Olsen/bison/1417_092719_Bison1-1.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-2.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-3.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-4.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-1-5.fastq
/work/gif5/archiveNova/Olsen/bison/1417_093019_Bison-2-1.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-2.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-3.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-4.fastq
/work/gif5/archiveNova/Olsen/bison/1417_100219_Bison-2-5.fastq
```


**HiC Location**
```
/work/gif5/archiveNova/Olsen/PhaseGenomics2020/bison-olsen_S3HiC_R1.fastq
/work/gif5/archiveNova/Olsen/PhaseGenomics2020/bison-olsen_S3HiC_R2.fastq
```

**Genome Location Unmodified for Deposition**
```
/work/gif4/gif/remkv6/Olsen/Bison/40_FinalFileSet/FinalBisonGenome.fasta
```
**Genome Annotation Unmodified for Deposition**
```
/work/gif4/gif/remkv6/Olsen/Bison/40_FinalFileSet/SortedFunctionalAnnotationBison.gff3
```

Format the annotation for deposition to NCBI
```
/work/gif3/masonbrink/Olsen/01_Bison/11_NCBIAnnotationSubmission
```
Gene
```

```
### Rerun functional annotations for bison and tutorial

```
#create proteins
ml micromamba; source activate cufflinks; gffread -g FinalBisonGenome.fasta  NoFunctionAnnotationBison.gff3 -y BisonProteins.fasta
#remove stops
sed -i 's/\.//g'  BisonProteins.fasta

#run diamond blastp to nr
echo "sh runMegablastNR.sh BisonProteins.fasta" >Blast.sh


############################################
#!/bin/bash

ml gcc/10.2.0-zuvaafu;ml  diamond/2.0.4-ks7d543; ml diamond-DB;
FASTA="$1"
diamond blastp \
--query ${FASTA} \
-d /work/LAS/BioDatabase/diamondDB/nr/current/nr \
--outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore stitle \
--strand both \
--query-cover .5 \
--id 0.5  > ${FASTA%.*}.vs.nr.diamond.out
############################################
```

### Compute genome coverage

#total length of gridion nanopore reads  
95,385,388,928
#total length of the genome
2,668,100,252