# Start assembly of bison genome with nanopore data using Canu


```
#/work/gif/remkv6/Olsen/03_Flye
Version  Flye 2.6-release
cat  ../02_poreChop/Porechop/x*fastq >AllTrimmedNanopore.fastq

ml miniconda3; source activate flye;flye --resume --nano-raw AllTrimmedNanopore.fastq -g 3g -o /work/gif/remkv6/Olsen/03_Flye -t 30 --asm-coverage 30

Used node with 370Gb ram,  the job failes due to memory shortage
```
