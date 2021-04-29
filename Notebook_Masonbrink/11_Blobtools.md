# Run blobtools on the Bison genome

### Set up blast of contigs to NT
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/02_megablast

ln -s ../../07_ContigPurge/BigContigs.fasta
ln -s ../../07_ContigPurge/LittleContigs.fasta

fasta-splitter.pl --n-parts 31 BigContigs.fasta
fasta-splitter.pl --n-parts 40  LittleContigs.fasta


for f in *part* ; do echo "sh runMegablast.sh "$f;done >blast.sh
```

runMegablast.sh
```
#!/bin/bash
#wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/taxdb.tar.gz
#tar -zxvf taxdb.tar.gz

ml gcc/10.2.0-zuvaafu; ml blast-plus/2.11.0-py3-4pqzweg
FASTA="$1"
blastn \
-task blastn \
-query ${FASTA} \
-db /work/gif/databases/Blast/NT-DB/nt \
-outfmt '6 qseqid staxids bitscore std sscinames sskingdoms stitle' \
-culling_limit 10 \
-num_threads 36 \
-evalue 1e-3 \
-out ${FASTA%.**}.vs.nt.cul5.1e25.megablast.out

```

;)


### Run blobtools
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/03_Blobenate
ln -s ../01_NanoporeMapping/AllNanoporeReads_PGA_assembly_minimap2_sorted.bam
ln -s ../01_NanoporeMapping/PGA_assembly.fasta
cat ../02_megablast/*out >Allblasts.out

ln -s ../../09_BUSCOComparisons/03_PhaseAndMeAssembly2/PGA_assembly2Busco/run_cetartiodactyla_odb10/full_table.tsv

module load singularity;module load blobtools2;
singularity shell /opt/rit/singularity/images/blobtools2/2.2.0/blobtools2.simg

blobtools create --fasta PGA_assembly.fasta --cov AllNanoporeReads_PGA_assembly_minimap2_sorted.bam --hits Allblasts.out --busco full_table.tsv --taxdump taxdump  test


#connect to novaDTN through my pc's terminal
/work/gif/remkv6/Olsen/Bison/08_Blobtools/03_Blobenate
module load singularity;module load blobtools2;
singularity shell /opt/rit/singularity/images/blobtools2/2.2.0/blobtools2.simg

blobtools view --interactive ElkBlob


#Took default circle picture of PGA assembly 2, mapped nanopore reads, blastn to NCBI nt
```
![Blobtools BlobplotCircle](./Assets/ElkBlob.blob.circle.png)
![Blobtools Cumulative](./Assets/ElkBlob.cumulative.png)
![Blobtools SnailPlot](./Assets/ElkBlob.snail.png)
