#  Need to find the repeats in the genome


### Set up the job
```
#/work/gif/remkv6/Olsen/Bison/10_RepeatModelerMasker

conda create -n repeatmodeler2
conda install -c bioconda repeatmodeler

ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta
BuildDatabase -name bison PGA_assembly.fasta


echo "ml miniconda3; source activate repeatmodeler2; RepeatModeler -database bison -pa 36" >Modeler2.sh
makeSLURMs.py 1 Modeler2.sh
sbatch Modeler2_0.sub

```
