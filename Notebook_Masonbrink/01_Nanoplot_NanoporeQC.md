## Use Nanoplot to test the quality of the nanopore reads for bison



### Install nanoplot
```
#/work/gif/remkv6/Olsen/01_nanoplot

ml miniconda2
conda create -n nanoplot python=3.5
source activate nanoplot
 conda install -c bioconda nanoplot


NanoPlot --version
NanoPlot 1.28.4

```


### prepare raw files
```
#Concatenate all raw reads
#/work/gif/archiveNova/Olsen/bison/
cat /work/gif/archiveNova/Olsen/bison/*/*/fastq_pass/*fastq > AllNanoporeReads.fastq
```

### Run Nanoplot

```
##/work/gif/remkv6/Olsen/01_nanoplot
ln -s /work/gif/archiveNova/Olsen/bison/AllNanoporeReads.fastq

echo " ml miniconda2; source activate nanoplot; NanoPlot -t 36 --huge -o NanoPlot_out --minlength 1000 -f jpg --N50 --title \"Bison Nanopore Sequencing\" --dpi 1000 --store --fastq AllNanoporeReads.fastq" >nanoplot.sh

```


### Results

![HistogramReadlength](./Assets/HistogramReadlength.jpg)
![LengthvsQualityScatterPlot_dot](./Assets/LengthvsQualityScatterPlot_dot.jpg)
![LengthvsQualityScatterPlot_kde](./Assets/LengthvsQualityScatterPlot_kde.jpg)
![LogTransformed_HistogramReadlength](./Assets/LogTransformed_HistogramReadlength.jpg)
![Weighted_HistogramReadlength](./Assets/Weighted_HistogramReadlength.jpg)
![Weighted_LogTransformed_HistogramReadlength](./Assets/Weighted_LogTransformed_HistogramReadlength.jpg)
![Yield_By_Length](./Assets/Yield_By_Length.jpg)
