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

### Mapping stats
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/01_NanoporeMapping

samtools flagstat AllNanoporeReads_PGA_assembly_minimap2.sam
12626524 + 0 in total (QC-passed reads + QC-failed reads)
3170948 + 0 secondary
705030 + 0 supplementary
0 + 0 duplicates
12540374 + 0 mapped (99.32% : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```


###  Extract unmapped reads and blast to NT
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/01_NanoporeMapping
samtools view  -f 4 AllNanoporeReads_PGA_assembly_minimap2.sam |samtools fastq - >unmapped.fastq
[M::bam2fq_mainloop] discarded 0 singletons
[M::bam2fq_mainloop] processed 86150 reads

/work/gif/remkv6/Olsen/Bison/08_Blobtools/01_NanoporeMapping/01_MegablastUnmapped
ln -s ../unmapped.fastq
sed -n '1~4s/^@/>/p;2~4p' unmapped.fastq >unmapped.fasta

```


### Convert to sorted bam for blobtools
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/01_NanoporeMapping
echo "mkdir TEMP; ml samtools; samtools view --threads 24 -b -o AllNanoporeReads_PGA_assembly_minimap2.bam AllNanoporeReads_PGA_assembly_minimap2.sam; samtools sort -o AllNanoporeReads_PGA_assembly_minimap2_sorted.bam -T TEMP --threads 24 AllNanoporeReads_PGA_assembly_minimap2.bam" >sam2sortedBam.sh


```
