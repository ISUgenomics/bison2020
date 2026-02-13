# Use Augustus to decide whether a gene is a pseudogene or not in each species

### Dolphin
```
/work/gif3/masonbrink/Olsen/01_Bison/13_TestForPseudogenization

ln -s ../09_DuplicationInvestigation/GCF_011762595.1_mTurTru1.mat.Y_genomic.fna
samtools faidx GCF_011762595.1_mTurTru1.mat.Y_genomic.fna NC_047044.1:51944744-51947847 >TurTruTransposition.fasta
augustus --species=human TurTruTransposition.fasta >TurTruTranspositionAugustus.txt
#Only RESTC was found
MELESLELSVVQPRPVFEVSAASEPYSANKDPPRETPVAEDKCKNLKTKPFRCKPCQYEAESEEQFVHHIRVHSATKFFVEESAEKQAKARECGSSTGEEGDFSKGPIRCDSCGYNTNRYDHYTAHLKHHTRAGDNERVYKGIICTYTT

samtools faidx GCF_011762595.1_mTurTru1.mat.Y_genomic.fna NC_047038.1:75749265-76150403 >TurTruDuplication.fasta


```