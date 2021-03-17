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


# Results

```
General summary:        
Mean read length:                10,900.5
Mean read quality:                   12.4
Median read length:               3,699.0
Median read quality:                 12.8
Number of reads:              8,750,546.0
Read length N50:                 30,453.0
Total bases:             95,385,388,928.0
Number, percentage and megabases of reads above quality cutoffs
>Q5:    8750546 (100.0%) 95385.4Mb
>Q7:    8750539 (100.0%) 95385.3Mb
>Q10:   7557726 (86.4%) 84646.1Mb
>Q12:   5541513 (63.3%) 64545.2Mb
>Q15:   627171 (7.2%) 5607.0Mb
Top 5 highest mean basecall quality scores and their read lengths
1:      22.7 (151)
2:      22.1 (195)
3:      21.7 (182)
4:      21.7 (226)
5:      21.5 (146)
Top 5 longest reads and their mean basecall quality score
1:      262646 (12.8)
2:      260414 (11.3)
3:      259168 (12.5)
4:      258978 (13.7)
5:      254252 (12.2)

```

![HistogramReadlength](./Assets/HistogramReadlength.jpg)
![LengthvsQualityScatterPlot_dot](./Assets/LengthvsQualityScatterPlot_dot.jpg)
![LengthvsQualityScatterPlot_kde](./Assets/LengthvsQualityScatterPlot_kde.jpg)
![LogTransformed_HistogramReadlength](./Assets/LogTransformed_HistogramReadlength.jpg)
![Weighted_HistogramReadlength](./Assets/Weighted_HistogramReadlength.jpg)
![Weighted_LogTransformed_HistogramReadlength](./Assets/Weighted_LogTransformed_HistogramReadlength.jpg)
![Yield_By_Length](./Assets/Yield_By_Length.jpg)
