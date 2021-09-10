# Create a purge duped genome

Purge_dups removes haplotigs from an assembly.

* condo: /ptmp/GIF/severin/Olsen/bison/01_purgeDups
* Sep 24, 2020


## Softlink the raw nanopore data and genome
```
ln -s /work/GIF/remkv6/Olsen/Bison/01_Data/AllTrimmedNanopore.fastq

ln -s /work/GIF/remkv6/Olsen/Bison/03_Flye/assembly.fasta
```

## Run minimap2
```
singularity exec /work/GIF/containers/quay.io-biocontainers-minimap2-2.17--hed695b0_3.img minimap2 --version
WARNING: Skipping mount /opt/rit/spack-app/linux-rhel7-x86_64/
```

```
nextflow run minimap2.nf --genome assembly.fasta --chunkSize 25000 --reads AllTrimmedNanopore.fastq -profile condo,singularity --outdir bisonpurge -resume
N E X T F L O W  ~  version 20.07.1
Launching `minimap2.nf` [pedantic_galileo] - revision: 9bfe81280b
executor >  slurm (166)
[94/a50437] process > runMinimap2 (168) [100%] 174 of 174, cached: 8 ✔
Completed at: 24-Sep-2020 13:07:29
Duration    : 1h 17s
CPU hours   : 17.1 (4.9% cached)
Succeeded   : 166
Cached      : 8
```


## Zip the alignment and run basic stats

```
gzip -c bisonpurge/aligned_combined.paf >aligned_combined.paf.gz
git clone git@github.com:dfguan/purge_dups.git
ln -s purge_dups/bin/
```

```
bin/pbcstat aligned_combined.paf.gz
Program starts
[M::aa_pb] collecting positions from paf file
[M::aa_pb] calculating coverage for each base on genome
[M::aa_pb] print coverage histogram for the contigs
[M::aa_pb] print coverage for each base of the contigs
[M::aa_pb] print average coverage for each 1024 base of the contigs
[M::aa_pb] release coverage vector space
[M::aa_pb] release sequence vector space
Program finished successfully

creates these files
PB.base.cov  PB.cov.wig  PB.stat

bin/calcuts PB.stat > cutoffs 2>calcults.log
```

```
more calcults.log
[M::calcuts] Find 1 peaks
[M::calcuts] mean: 17, peak: 16, mean larger than peak, treat as diploid assembly
[W::calcuts] mean is not significantly different with peak, please recheck the cutoffs

```

## split assembly

```
bin/split_fa assembly.fasta > assembly.split
```

the split assembly has a few more contigs suggesting it is splitting the larger scaffolds.
```
grep ">" assembly.fasta  | wc -l
4515
grep ">" assembly.split  | wc -l
4657
```


## Run self-self alignment

```
singularity exec /work/GIF/containers/quay.io-biocontainers-minimap2-2.17--hed695b0_3.img minimap2 --xasm5 -DP assembly.split assembly.split | gzip -c - > assembly_asm.split.self.paf.gz
```

## Purge haplotigs and overlaps with the following command.

```
bin/purge_dups -2 -T cutoffs -c PB.base.cov assembly_asm.split.self.paf.gz > dups.bed 2> purge_dups.log
```
Output

```
WARNING: Skipping mount /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/singularity-3.5.2-ewuuq5o5hv4r6lilhim47o5xzcu6cx4t/var/singularity/mnt/session/etc/resolv.conf [files]: /etc/resolv.conf doesn't exist in container
[M::mm_idx_gen::39.812*1.63] collected minimizers
[M::mm_idx_gen::47.303*1.84] sorted minimizers
[M::main::47.303*1.84] loaded/built the index for 4657 target sequence(s)
[M::mm_mapopt_update::50.633*1.78] mid_occ = 194
[M::mm_idx_stat] kmer size: 19; skip: 19; is_hpc: 0; #seq: 4657
[M::mm_idx_stat::52.404*1.76] distinct minimizers: 190156696 (93.53% are singletons); average occurrences: 1.472; average spacing: 10.003
[M::worker_pipeline::105.921*2.22] mapped 749 sequences
[M::worker_pipeline::142.680*2.41] mapped 391 sequences
[M::worker_pipeline::194.604*2.55] mapped 947 sequences
[M::worker_pipeline::251.997*2.60] mapped 1844 sequences
[M::worker_pipeline::292.314*2.64] mapped 593 sequences
[M::worker_pipeline::306.447*2.59] mapped 133 sequences
[M::main] Version: 2.17-r941
[M::main] CMD: minimap2 -xasm5 -DP assembly.split assembly.split
[M::main] Real time: 306.751 sec; CPU: 794.467 sec; Peak RSS: 13.049 GB
```


## Get purged primary and haplotig sequences from draft assembly

```
bin/get_seqs -e dups.bed assembly.fasta
```

OUTPUT

```
ls -lha hap.fa
-rw-r--r--. 1 severin its-hpc-condo-severin 0 Sep 24 13:53 hap.fa
ls -lha purged.fa
-rw-r--r--. 1 severin its-hpc-condo-severin 2.7G Sep 24 13:53 purged.fa
```



No haplotigs were identified.
