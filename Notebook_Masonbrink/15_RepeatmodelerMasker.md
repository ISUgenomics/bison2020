#  Need to find the repeats in the genome


### Set up repeatmodeler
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


### Run repeatmasker on genome with repeatmodeler consensii file
```
#doesnt mask small rna pseudogenes, softmasks,
sed 's/__/\t/g'  PGA_assembly.fasta  |awk '{print $1}' >RevisedNamesPGA_assembly.fasta

ml miniconda3; source activate repeatmasker; RepeatMasker -pa 36 -norna  -dir RepeatmaskerOut -small -gff -lib consensi.fa PGA_assembly.fasta

```

### Run repeatmasker on rna polished genome
```
/work/gif/remkv6/Olsen/Bison/10_RepeatModelerMasker
ln -s ../33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta

ml miniconda3; source activate repeatmodeler2 ; BuildDatabase -name bisonRNAPol FixedRNAPolishedBisonGenome.fasta
echo "ml miniconda3; source activate repeatmodeler2; RepeatModeler -database bisonRNAPol -pa 36" >Modeler2.sh


ml miniconda3; source activate repeatmasker; RepeatMasker -pa 36 -norna  -dir FinalRNAPolishRepeatmaskerOut -small -gff -lib consensi.fa  FixedRNAPolishedBisonGenome.fasta
```
