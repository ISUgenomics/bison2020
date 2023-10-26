# Investigate the assembly of bison using juicer to compare


### Resources
```



```

### Juicer
```


REFERENCES
#/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/10_TN8/references
ln -s /work/gif/remkv6/Olsen/Bison/03_Flye/03_Flye_FromCondo/assembly.fasta
ml bwa; bwa index assembly.fasta

FASTQ
#/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/10_TN8/fastq
ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/bison-olsen_S3HiC_R1.fastq hic_R1.fastq
ln -s /work/gif/archiveNova/Olsen/PhaseGenomics2020/bison-olsen_S3HiC_R2.fastq hic_R2.fastq


#/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/10_TN8
bioawk -c fastx '{print $name"\t"length($seq)}' references/assembly.fasta >chrom.sizes

SPLITS
/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/10_TN8/splits
split -a 3 -l 90000000 -d --additional-suffix=_R2.fastq ../fastq/hic_R2.fastq
split -a 3 -l 90000000 -d --additional-suffix=_R1.fastq ../fastq/hic_R1.fastq


ml jdk; ml bwa; ml juicer/1.5.7; juicer.sh -d /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer -p /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/chrom_sizes -s none -z /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/references/assembly.fasta  -q short -Q 2:00:00 -l medium -L 12:00:00 -t 36

```

### 3D-DNA runs

```
#/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/01_3d-dnaDefault
ln -s ../merged_nodups.txt
ln -s ../../references/assembly.fasta
echo "module load miniconda3/4.3.30-qdauveb;source activate 3d-dna;module load jdk;module load parallel;cd /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/01_3d-dnaDefault ;bash run-asm-pipeline.sh  /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/01_3d-dnaDefault/assembly.fasta /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/01_3d-dnaDefault/merged_nodups.txt ">> 3Ddna.sh

#/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/02_3d-dnaRepCov
ln -s ../merged_nodups.txt
ln -s ../../references/assembly.fasta
echo "module load miniconda3/4.3.30-qdauveb;source activate 3d-dna;module load jdk;module load parallel;cd /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/02_3d-dnaRepCov/;bash run-asm-pipeline.sh --editor-repeat-coverage 20 /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/02_3d-dnaRepCov/assembly.fasta /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/02_3d-dnaRepCov/merged_nodups.txt" >>3Ddna.sh

#/work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/03_3d-dnaDiploidRepCov
ln -s ../merged_nodups.txt
ln -s ../../references/assembly.fasta
echo "module load miniconda3/4.3.30-qdauveb;source activate 3d-dna;module load jdk;module load parallel;cd /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/03_3d-dnaDiploidRepCov;bash run-asm-pipeline.sh -m diploid --editor-repeat-coverage 20 /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned/03_3d-dnaDiploidRepCov/assembly.fasta /work/gif/remkv6/Olsen/Bison/06_Juicer/01_RunJuicer/aligned//03_3d-dnaDiploidRepCov/merged_nodups.txt " >> 3Ddna.sh

```


I used the RepCov assembly to Juicebox.  This resulted in 31 pseudomolecules and a whole bunch of little contigs. 
