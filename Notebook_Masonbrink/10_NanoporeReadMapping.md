# Need to map reads to the genome to decide if a small contig is an assembly artifact.


### Run minimap
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/01_NanoporeMapping
ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta
ln -s /work/gif/archiveNova/Olsen/bison/AllNanoporeReads.fastq

sh runMinimap.sh AllNanoporeReads.fastq PGA_assembly.fasta
```
runMinimap.sh
```
########################
#!/bin/bash
query=$1
target=$2
outname="${query%.*}_${target%.*}_minimap2.sam"
module load minimap2
minimap2 -x map-ont -k15 -a -t 36 $target $query > ${outname}
##########################
```
