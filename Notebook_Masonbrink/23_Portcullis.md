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

ln -s ../33_RealignRNA_toRNAPolish/FixedRNAPolishedBisonGenome.fasta
ln -s ../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam
ln -s ../33_RealignRNA_toRNAPolish/MergedRNA_sorted.bam.bai
```


### Run portcullis
```
/work/gif/remkv6/Olsen/Bison/20_Portcullis


echo "ml singularity; singularity exec portcullis.img portcullis full -t 36 FixedRNAPolishedBisonGenome.fasta MergedRNA_sorted.bam
" >portcullis.sh

```


### Portcullis results 
```
/work/gif/remkv6/Olsen/Bison/20_Portcullis/portcullis_out/3-filt
```
General stats
```
Final stats:
- Processed 2582784090 alignments.
- Alignment query length statistics: min: 100; mean: 100; max: 100;
- Found 1662071 junctions from 133686461 spliced alignments.
- Found 2449097629 unspliced alignments.


Input contained 1662071 junctions.
Output contains 978538 junctions.
Filtered out 683533 junctions.


```
Number of splicing junctions found
```

Sequence           unspliced         spliced           total
Chromosome_01_pilon        172483908         5210726       177694634
Chromosome_02_pilon         40790734         8570984        49361718
Chromosome_03_pilon         78403830         6465606        84869436
Chromosome_04_pilon         39519138         7176664        46695802
Chromosome_05_pilon         26682500         2552542        29235042
Chromosome_06_pilon         37459165         7684865        45144030
Chromosome_07_pilon         71489214         4495286        75984500
Chromosome_08_pilon         43984673         8402169        52386842
Chromosome_09_pilon         82603268         4972248        87575516
Chromosome_10_pilon         68479855         2225431        70705286
Chromosome_11_pilon        339219541         5563689       344783230
Chromosome_12_pilon         13572405         1701493        15273898
Chromosome_13_pilon         24407430         2372212        26779642
Chromosome_14_pilon         21517577         4325211        25842788
Chromosome_15_pilon        177900259         4076685       181976944
Chromosome_16_pilon         84618105         3230977        87849082
Chromosome_17_pilon         39929374         9537888        49467262
Chromosome_18_pilon         11725287         1803235        13528522
Chromosome_19_pilon         40480997         6875649        47356646
Chromosome_20_pilon         53167797         4480041        57647838
Chromosome_21_pilon         40536674         5857982        46394656
Chromosome_22_pilon         10712989         1228929        11941918
Chromosome_23_pilon         16462159         3815529        20277688
Chromosome_24_pilon         89828263         5349747        95178010
Chromosome_25_pilon         27067226         3311118        30378344
Chromosome_26_pilon         12487413         2374733        14862146
Chromosome_27_pilon         87150599         1120605        88271204
Chromosome_28_pilon         11064412         1984244        13048656
Chromosome_29_pilon         16319360         3809396        20128756
Chromosome_X_pilon         172417770         2597342       175015112
Chromosome_Y_pilon         161132238          496036       161628274
Contig_01_pilon        39707             681           40388
Contig_02_pilon            0               0               0
Contig_03_pilon    335441677           16509       335458186
Contig_04_pilon          130               0             130
Contig_05_pilon          437               1             438
Contig_06_pilon           68               0              68
Contig_07_pilon         1450               8            1458
```


Create a trusted introns file
```
less portcullis_filtered.pass.junctions.bed |cut -f 1,2,3 |awk 'NR>1' >TrustedSplicingJunctions.bed
```
