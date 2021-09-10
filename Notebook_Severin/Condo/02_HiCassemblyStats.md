# Assembly stats after Hi-C


```
nextflow run isugifNF/assemblystats --genomes "PGA_assembly.fasta" --outdir PGAStats --threads 16 --options "-l mammalia_odb10" -profile nova,singularity
```

## Original Assembly
```
out_dir/assemblyStats/bison-olsen.assemblyStats
::::::::::::::
Number of Scaffolds:                 4527
Total Nucleotide content             2800683696
Longest Scaffolds:                    101595902 89123036 71741953 67382352 64785861      >contig_229 >contig_236 >scaffold_1208 >contig_833 >contig_337
Shortest Scaffolds:                  248 336 395 456 472         >contig_2703 >contig_11131 >contig_4138 >contig_2192 >contig_10505
Mean Scaffold Size                   618662
Median Scaffold length               6036.0
N50 Scaffold length                  28701998
L50 Scaffold length                  30
N90 Scaffold length                  2833379
L90 Scaffold length                  141

                                      #Scaffs   % Scaffolds      Nucleotides     % Nucleotide Content
Number of Scaffolds [0-1K) nt         395        8.725 %         294679                  0.010 %
Number of Scaffolds [1K-10K) nt       2236       49.39 %         8392935         0.299 %
Number of Scaffolds [10K-100K) nt     1089       24.05 %         48026510        1.714 %
Number of Scaffolds [100K-1M) nt      627        13.85 %         156607401       5.591 %
Number of Scaffolds [1M-10M) nt       110        2.429 %         471372790       16.83 %
Number of Scaffolds > 10M nt          70         1.546 %         2115989381      75.55 %
```

## Assembly after Hi-C

```
::::::::::::::
out_dir/assemblyStats/PGA_assembly.assemblyStats
::::::::::::::
Number of Scaffolds:                 3126
Total Nucleotide content             2800823796
Longest Scaffolds:                    159089406 145951305 136981730 126530276 120514515          >PGA_scaffold19__53_contigs__length_159089406 >PGA_scaffold17__164_cont
igs__length_145951305 >PGA_scaffold0__21_contigs__length_136981730 >PGA_scaffold26__177_contigs__length_126530276 >PGA_scaffold18__89_contigs__length_120514515
Shortest Scaffolds:                  248 395 456 472 484         >contig_2703__unscaffolded >contig_4138__unscaffolded >contig_2192__unscaffolded >contig_10505__unscaff
olded >contig_7629__unscaffolded
Mean Scaffold Size                   895976
Median Scaffold length               5157.0
N50 Scaffold length                  102537418
L50 Scaffold length                  12
N90 Scaffold length                  51725159
L90 Scaffold length                  27

                                      #Scaffs   % Scaffolds      Nucleotides     % Nucleotide Content
Number of Scaffolds [0-1K) nt         322        10.30 %         237845                  0.008 %
Number of Scaffolds [1K-10K) nt       1616       51.69 %         5902941         0.210 %
Number of Scaffolds [10K-100K) nt     752        24.05 %         33182589        1.184 %
Number of Scaffolds [100K-1M) nt      405        12.95 %         94531896        3.375 %
Number of Scaffolds [1M-10M) nt       1          0.031 %         1160818         0.041 %
Number of Scaffolds > 10M nt          30         0.959 %         2665807707      95.17 %
```
