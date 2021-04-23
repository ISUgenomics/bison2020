# Identify contigs that need elimination from the assembly.  
Most of these are likely misassemblies in the genome that could not be place, fragments of misassemblies from JB, read errors that are not true representations of the genome, real contigs that lacked HiC signal, user error, etc.

### Contigs that are redundant with assembly?
```
/work/gif/remkv6/Olsen/Bison/07_ContigPurge
ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta

ml cdbfasta; cdbfasta PGA_assembly.fasta
2941 entries from file PGA_assembly.fasta were indexed in file PGA_assembly.fasta.cidx

bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2<1000000' |wc
  2910    5820   91667
bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2>1000000' |wc
    31      62    1658

bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2<1000000 {print $1}' |cdbyank PGA_assembly.fasta >LittleContigs.fasta
bioawk -c fastx '{print $name,length($seq)}' PGA_assembly.fasta |awk '$2>999999 {print $1}' |cdbyank PGA_assembly.fasta >BigContigs.fasta


ml blast-plus/2.6
makeblastdb -in BigContigs.fasta -dbtype nucl -out BigContigs
ml blast-plus; blastn -db BigContigs -query LittleContigs.fasta -num_threads 36 -outfmt 6 -dust no -out Little2Big.blastout
```
### Contigs that are repeats
```

```
### Contigs that are contaminants
