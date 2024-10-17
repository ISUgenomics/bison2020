# Confirm Divergent Gene structure with 


### Map long reads
```
/work/gif4/gif/remkv6/Olsen/Bison/45_LongReadConfirmation

ln -s ../02_poreChop/Porechop/AllNanoporeReads.fastq
ln -s ../40_FinalFileSet/FinalBisonGenome.fasta

echo "sh runMinimapNbamSort.sh AllNanoporeReads.fastq FinalBisonGenome.fasta" >longreadMapping.sh

#runMinimap.sh
##############################################################################
#!/bin/bash
query=$1
target=$2
outname="${query%.*}_${target%.*}_minimap2.sam"
module load minimap2
minimap2 -x asm5 -a -t 36 $target $query > ${outname}

ml samtools;samtools view --threads 36 -b -o ${outname%.*}.bam ${outname}
samtools sort  -o ${outname%.*}_sorted.bam -T TEMP --threads 36 ${outname%.*}.bam
samtools index ${outname%.*}_sorted.bam
##############################################################################
```
##### examine Bisbis_mRNA5156-5159
```
/work/gif4/gif/remkv6/Olsen/Bison/45_LongReadConfirmation
samtools view -b -h AllNanoporeReads_FinalBisonGenome_minimap2_sorted.bam  "Chromosome_06_pilon:45300000-45600000" >mRNA5157.bam
samtools index mRNA5157.bam
Reads were not long enough to span the four duplicate genes. The region is not high coverage in general. plenty of gaps in these alignments. 
```

##### Loop through gene regions to check mapping of long reads
```
/work/gif3/masonbrink/Olsen/01_Bison/08_ConfirmGenomeStructure

cp /work/gif4/gif/remkv6/Olsen/Bison/40_FinalFileSet/FinalBisonGenome.fasta .
cp /work/gif4/gif/remkv6/Olsen/Bison/40_FinalFileSet/FinalBisonGenome.fasta.fai .

```

### Genome to genome comparison of Bisbis_mRNA5156-5159
Is there really a tandem duplication in the genome here or is it only in my genome?
```
/work/gif3/masonbrink/Olsen/01_Bison/08_ConfirmGenomeStructure
```
##### Stroupe et al
```
ln -s ../01_Dotplots/01_StroupeBison/RenamedStroupeBison.fasta
ln -s /work/gif4/gif/remkv6/Olsen/Bison/45_LongReadConfirmation/Chr6Duplicate4Blast.fasta

cp ~/common_scripts/runMinimap.sh .
sh runMinimap.sh Chr6Duplicate4Blast.fasta RenamedStroupeBison.fasta

Chromosome_06_pilon:45300000-45600000   300001  12      299988  -       STR_6   123378971       77756676        78056652        258076  300475  60      tp:A:P  cm:i:24906      s1:i:257954     s2:i:2665       dv:f:0.0023

Nearly exact sequence in Stroupe et al. 
```
##### Oppenheimer et al
```
ln -s ../01_Dotplots/02_OppenheimerBison/RenamedOppenheimerBison.fasta
sh runMinimap.sh Chr6Duplicate4Blast.fasta RenamedOppenheimerBison.fasta

Chromosome_06_pilon:45300000-45600000   300001  12      299988  -       Opp_6   118452222       72766162        73065996        257216  300427  60      tp:A:P  cm:i:24777      s1:i:257092     s2:i:2664       dv:f:0.0025
```

##### Cattle GCF_002263795.1_ARS-UCD1.2_genomic.fna
```
ln -s /work/gif4/gif/remkv6/Olsen/Bison/41_Synteny/01_Cattle/GCF_002263795.1_ARS-UCD1.2_genomic.fna CattleGenome.fasta
sh runMinimap.sh Chr6Duplicate4Blast.fasta CattleGenome.fasta

Chromosome_06_pilon:45300000-45600000   300001  12      299988  -       NC_037333.1     117806340       72128514        72426948        227336  303866  60      tp:A:P  cm:i:20956      s1:i:227022     s2:i:139          dv:f:0.0114

Looked into this region of the genome on ncbi and find that they do not predict this gene though the region is very similar.
Genes annotated on Bos taurus (cattle) ARS-UCD2.0 (GCF_002263795.3).Interestingly, when I blast this genomic region to nt online it only finds four accessions from three species (reindeer:(OX596114.1, OX459968.2), rocky mountain elk:OU343083.1, and reeves muntjac: OZ005646.1) that can match a reasonable amount of this genomic region (84-85% query cover), versus everything else that could only find the RE-1 transcript out of it (max 4% query cover). 
```


### Self Alignments
##### Self alignment of this region with blast
```
/work/gif4/gif/remkv6/Olsen/Bison/45_LongReadConfirmation

samtools faidx  FinalBisonGenome.fasta "Chromosome_06_pilon:45300000-45600000" >Chr6Duplicate4Blast.fasta

makeblastdb -in Chr6Duplicate4Blast.fasta -dbtype nucl
blastn -db Chr6Duplicate4Blast.fasta -outfmt 6 -num_threads 8 -out Chr6Duplicate4BlastSelf.out -query Chr6Duplicate4Blast.fasta

less Chr6Duplicate4BlastSelf.out |awk 'NR>1 && $4>999' |sort -k7,8n |awk '{print $1"\t"$7"\t"$8"\t"$9"\t"$10}' |sort -k4,5 |less

hard to get a good estimate on the size with this, but nearly every hit is below 90% identity.

#if score was above 999 and not the primary hit, remaining hits multiply identity by 100, get summary. 
 less Chr6Duplicate4BlastSelf.out |awk 'NR>2 && $4>999' |awk '{print $3*100}' |summary.sh
Total:  1,015,194
Count:  119
Mean:   8,531
Median: 8,588
Min:    7,639
Max:    9,587


85.31% average identity of hits with scores greater than 999!
```

##### Self alignment with minimap
```
/work/gif4/gif/remkv6/Olsen/Bison/45_LongReadConfirmation
cp ~/common_scripts/runMinimap.sh .
vi runMinimap.sh
sh runMinimap.sh Chr6Duplicate4Blast.fasta Chr6Duplicate4Blast.fasta

even with asm20 (5% max divergence), I cannot get a second alignment beyond the primary.
```