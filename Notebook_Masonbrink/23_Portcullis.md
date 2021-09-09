#  Need to identify high quality splicing junctions in the Bison bam files


### Installation
```
/work/gif/remkv6/Olsen/Bison/20_Portcullis

# First download the container:
ml singularity
singularity pull --name portcullis.img shub://maplesond/portcullis:master
singularity exec portcullis.img portcullis --help
```

### Setup file structure
```
/work/gif/remkv6/Olsen/Bison/20_Portcullis

#read alignments and indices
for f in ../15_AlignRNAseq/*bam; do ln -s $f;done
for f in ../15_AlignRNAseq/*bam.bai; do ln -s $f;done

#genome
../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
```


### Run portcullis
```
/work/gif/remkv6/Olsen/Bison/20_Portcullis


echo "ml singularity; singularity exec portcullis.img portcullis full -t 36 BisonbisonGenome.fasta SRR1659047Aligned.sortedByCoord.out.bam SRR1659048Aligned.sortedByCoord.out.bam SRR1659049Aligned.sortedByCoord.out.bam SRR1659050Aligned.sortedByCoord.out.bam SRR1659051Aligned.sortedByCoord.out.bam SRR1659052Aligned.sortedByCoord.out.bam SRR1659053Aligned.sortedByCoord.out.bam SRR1659054Aligned.sortedByCoord.out.bam SRR1659055Aligned.sortedByCoord.out.bam SRR1659056Aligned.sortedByCoord.out.bam SRR1659057Aligned.sortedByCoord.out.bam SRR1659058Aligned.sortedByCoord.out.bam SRR1659059Aligned.sortedByCoord.out.bam SRR1659060Aligned.sortedByCoord.out.bam SRR1659061Aligned.sortedByCoord.out.bam SRR1659062Aligned.sortedByCoord.out.bam SRR1659063Aligned.sortedByCoord.out.bam SRR1659064Aligned.sortedByCoord.out.bam SRR1659065Aligned.sortedByCoord.out.bam SRR1659066Aligned.sortedByCoord.out.bam SRR1659067Aligned.sortedByCoord.out.bam SRR1659068Aligned.sortedByCoord.out.bam SRR1659069Aligned.sortedByCoord.out.bam SRR1659070Aligned.sortedByCoord.out.bam" >portcullis.sh
```


### Portcullis results
```
/work/gif/remkv6/Olsen/Bison/20_Portcullis/portcullis_out/3-filt
```
General stats
```
Final stats:
 - Processed 1991931944 alignments.
 - Alignment query length statistics: min: 100; mean: 100; max: 100;
 - Found 1582218 junctions from 260195891 spliced alignments.
 - Found 1731736053 unspliced alignments.

 Input contained 1582218 junctions.
 Output contains 882202 junctions.
 Filtered out 700016 junctions.

```
Number of splicing junctions found
```
Sequence           unspliced         spliced           total
Chromosome_01      125044301         9016895       134061196
Chromosome_02       33599661        10775537        44375198
Chromosome_03       41461568        23613430        65074998
Chromosome_04       34972111        10172311        45144422
Chromosome_X        17653536         4161868        21815404
Chromosome_05       19313118         3291506        22604624
Chromosome_06       20517606         9604502        30122108
Chromosome_07       44701173         5885769        50586942
Chromosome_08       27973949        10947657        38921606
Chromosome_09       81551732        11401384        92953116
Chromosome_10       15945556         3632706        19578262
Chromosome_11      375606015        36432599       412038614
Chromosome_12       11986902         3016782        15003684
Chromosome_13       14098886         3493406        17592292
Chromosome_14       18294515         5097145        23391660
Chromosome_15       23046255         5743907        28790162
Chromosome_16       17788117         4017727        21805844
Chromosome_17       27523437        11471399        38994836
Chromosome_18       10759567         2614081        13373648
Chromosome_19       30009398        10419580        40428978
Chromosome_20       22497505         9907001        32404506
Chromosome_21       29663196         8645194        38308390
Chromosome_22        8555134         1737234        10292368
Chromosome_23       14175609         4730951        18906560
Chromosome_24       83152306         8832058        91984364
Chromosome_25       18393730         5386746        23780476
Chromosome_26       11256893         2701719        13958612
Chromosome_27       72850516        11057542        83908058
Chromosome_28       10476705         2913691        13390396
Chromosome_29       14428284         5001524        19429808
Chromosome_Y       102883106         1621012       104504118
Contig_01              39260             914           40174
Contig_02                  2               0               2
Contig_03          351514360        12850086       364364446
Contig_04                130               0             130
Contig_05                439               1             440
Contig_06                 72               0              72
Contig_07               1403              27            1430

```


Create a trusted introns file
```
less portcullis_filtered.pass.junctions.bed |cut -f 1,2,3 |awk 'NR>1' >TrustedSplicingJunctions.bed
```
