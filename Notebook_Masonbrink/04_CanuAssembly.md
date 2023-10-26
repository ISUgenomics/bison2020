# Start assembly of bison genome with nanopore data using Canu
```
#/work/gif/remkv6/Olsen/04_Canu


JDK version -- 1.8.0_141
gnuplot version -- 5.2 patchlevel 0

ln -s ../03_Flye/AllTrimmedNanopore.fastq

ml miniconda3; source activate canu; ml gnuplot/5.2.0-py2-fnj3nkc; canu -p Bison -d /work/gif/remkv6/Olsen/04_Canu genomeSize=3.3g -nanopore-raw AllTrimmedNanopore.fastq -s SpecFile.txt

#SpecFile.txt
################################################################################
ovlMerThreshold=500
useGrid=true
gridEngine=slurm
gridEngineResourceOption="--time=96:00:00  --cpus-per-task=THREADS --mem-per-cpu=MEMORY"
stageDirectory=$TMPDIR
executiveMemory=10
executiveThreads=8
minReadLength=5000
minOverlapLength=1000
corMhapSensitivity=normal
ovlMerThreshold=500
utgOvlMerThreshold=200
################################################################################

#used node with 370Gb, crashes due to memory shortage
```


### Move data to condo and restart assembly

```
#/work/GIF/remkv6/Olsen/Bison/02_Canu

ln -s ../01_Data/AllTrimmedNanopore.fastq

ml miniconda3; source activate canu; canu -p Bison -d /work/GIF/remkv6/Olsen/Bison/02_Canu genomeSize=3.3g -nanopore-raw AllTrimmedNanopore.fastq -s SpecFile.txt

SpecFile.txt
###############################################################################
ovlMerThreshold=500
useGrid=true
gridEngine=slurm
gridEngineResourceOption="-N 1 --time=96:00:00  --cpus-per-task=THREADS --mem-per-cpu=MEMORY"
stageDirectory=$TMPDIR
executiveMemory=10
executiveThreads=8
minReadLength=5000
minOverlapLength=1000
corMhapSensitivity=normal
ovlMerThreshold=500
utgOvlMerThreshold=200
###############################################################################
```
This was not used. 