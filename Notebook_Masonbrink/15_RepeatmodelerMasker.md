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

ln -s RM_138503.TueDec141826072021/consensi.fa.classified

ml miniconda3; source activate repeatmasker; RepeatMasker -pa 36 -norna  -dir FinalRNAPolishRepeatmaskerOut -small -gff -lib consensi.fa.classified  FixedRNAPolishedBisonGenome.fasta
```


Results
```
==================================================
file name: FixedRNAPolishedBisonGenome.fasta
sequences:            38
total length: 2667846873 bp  (2667694935 bp excl N/X-runs)
GC level:         41.98 %
bases masked: 1146283858 bp ( 42.97 %)
==================================================
               number of      length   percentage
               elements*    occupied  of sequence
--------------------------------------------------
Retroelements       3705915    929632711 bp   34.85 %
   SINEs:           357834     35074620 bp    1.31 %
   Penelope              0            0 bp    0.00 %
   LINEs:           2834848    803282936 bp   30.11 %
    CRE/SLACS            0            0 bp    0.00 %
     L2/CR1/Rex     102309     13793046 bp    0.52 %
     R1/LOA/Jockey       0            0 bp    0.00 %
     R2/R4/NeSL          0            0 bp    0.00 %
     RTE/Bov-B      1263562    460280607 bp   17.25 %
     L1/CIN4        1227499    299914562 bp   11.24 %
   LTR elements:    513233     91275155 bp    3.42 %
     BEL/Pao             0            0 bp    0.00 %
     Ty1/Copia           0            0 bp    0.00 %
     Gypsy/DIRS1      2111       126745 bp    0.00 %
       Retroviral   505685     90309099 bp    3.39 %

DNA transposons     279353     42420563 bp    1.59 %
   hobo-Activator   179471     25701444 bp    0.96 %
   Tc1-IS630-Pogo    52158     12492990 bp    0.47 %
   En-Spm                0            0 bp    0.00 %
   MuDR-IS905            0            0 bp    0.00 %
   PiggyBac            257       110141 bp    0.00 %
   Tourist/Harbinger     0            0 bp    0.00 %
   Other (Mirage,        0            0 bp    0.00 %
    P-element, Transib)

Rolling-circles     256140     29574782 bp    1.11 %

Unclassified:       583164    122620556 bp    4.60 %

Total interspersed repeats:  1094673830 bp   41.03 %


Small RNA:               0            0 bp    0.00 %

Satellites:            216        50773 bp    0.00 %
Simple repeats:     428733     17926008 bp    0.67 %
Low complexity:      82373      4058465 bp    0.15 %
```
