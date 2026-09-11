# Create an illustration to describe the duplications in each species

### Identify genes 

```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes

for f in ../../../../09_DuplicationInvestigation/01_GenomeThreaderAlignments/*fasta ; do ln -s $f;done

samtools faidx ../../../../09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/02_SwapChircus/GCF_001704415.2_ARS1.2_genomic.fna NC_030813.1 >CHircusCorrectNC_030813.1.fasta
samtools faidx ../../../../09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa/GCF_000003025.6_Sscrofa11.1_genomic.fna NC_010450.4 >SscrofaCorrectNC_010450.4.fasta

ml augustus

for f in *fasta; do echo "augustus --species=human --gff3=on "$f" > "${f%.*}".augustusout" ;done >augustus.sh
```


Used chatgpt to extract 100kb coordinates around each of the two duplications, camel had far apart duplications so 50kb on each side of both duplications. 50kb surrounding dolphin's transposition as well. 


**Coordinates of interest** 
```
JAIOJX010000025.1:138959834-139541890
NC_089270.1:41949609-42450604
Chromosome_06:5270155-5680108
NC_030813.1:72660000-73050000
NC_056059.1:72798373-73200292
NC_059163.1:44908537-45329734
Chromosome_06_pilon:45260005-45659998
NC_037333.1:72070967-72461730
NC_080188.1:31137944-31668314
NC_090827.1:75371912-75962669
NC_047038.1:75649265-76250403
NC_087436.1:83989263-84210199
NC_087436.1:60802525-60994024
NC_062553.1:55720891-56141056
NC_010450.4:55930000-56365000
NC_047044.1:51894744-51997847
PVHT020000886.1:30340000-30600000 
NC_052179.1:141580000-141840000
```

Use these coordinates to extract the correct regions from the gffs
```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes

vi target_regions.tsv
sed -i 's/:/\t/g' target_regions.tsv
sed -i 's/-/\t/g' target_regions.tsv



#Left off here at 9/11/26 as I had anntoated the wrong accessions of c hircus and s scrofa.  
cat *gff3 >AllGFF3s.gff3

awk 'BEGIN{FS=OFS="\t"} NR==FNR{chr[NR]=$1;start[NR]=$2;end[NR]=$3;n=NR;next} $0!~/^#/ && $3=="gene"{for(i=1;i<=n;i++) if($1==chr[i] && $4<=end[i] && $5>=start[i]){print;break}}' target_regions.tsv AllGFF3s.gff3 > target_genes.gff3