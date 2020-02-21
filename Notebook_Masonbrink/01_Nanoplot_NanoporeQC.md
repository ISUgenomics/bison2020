## Use Nanoplot to test the quality of the nanopore reads for bison

### prepare raw files
```
#Concatenate all raw reads
#/work/gif/archiveNova/Olsen/bison/
cat /work/gif/archiveNova/Olsen/bison/*/*/fastq_pass/*fastq > AllNanoporeReads.fastq
```

###
```
##/work/gif/remkv6/Olsen/01_nanoplot
ln -s /work/gif/archiveNova/Olsen/bison/AllNanoporeReads.fastq

echo " ml miniconda2; source activate nanoplot; NanoPlot -t 36 --huge -o NanoPlot_out --minlength 1000 -f jpg --N50 --title \"Bison Nanopore Sequencing\" --dpi 1000 --store --fastq AllNanoporeReads.fastq" >nanoplot.sh

```


### Results


!![Nanoplot Results]('./Assets/NanoPlot-report.html')
