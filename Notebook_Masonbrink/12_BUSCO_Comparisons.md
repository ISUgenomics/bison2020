# Need to keep track of how changes to the genome affect busco genes
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons
#modified make script for max time on long node
cp cp ~/common_scripts/makeSLURMs.py
vi makeSLURMs.py
```


### FLYE Draft
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/01_FLYE_Draft

ln -s /work/gif/remkv6/Olsen/Bison/03_Flye/03_Flye_FromCondo/assembly.fasta
echo "ml miniconda3; source activate busco5_env ; busco -i assembly.fasta -o assemblyBusco -m geno --auto-lineage-euk -c 35 -f " >busco.sh
python ../makeSLURMs.py 1 busco.sh
sbatch busco_0.sub

--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:98.0%[S:92.5%,D:5.5%],F:2.0%,M:0.0%,n:255      |
|250    Complete BUSCOs (C)                       |
|236    Complete and single-copy BUSCOs (S)       |
|14     Complete and duplicated BUSCOs (D)        |
|5      Fragmented BUSCOs (F)                     |
|0      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:80.5%[S:79.4%,D:1.1%],F:4.9%,M:14.6%,n:13335   |
|10741  Complete BUSCOs (C)                       |
|10589  Complete and single-copy BUSCOs (S)       |
|152    Complete and duplicated BUSCOs (D)        |
|649    Fragmented BUSCOs (F)                     |
|1945   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------

```

### Phase Assembly 1
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/02_PhaseGenomicsAssembly1
ln -s ../../04_Synteny/PGA_assembly.fasta

echo "ml miniconda3; source activate busco5_env ; busco -i PGA_assembly.fasta -o PGA_assembly1Busco -m geno --auto-lineage-euk -c 35 -f " >busco.sh
python ../makeSLURMs.py 1 busco.sh
sbatch busco_0.sub

--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:98.0%[S:92.5%,D:5.5%],F:2.0%,M:0.0%,n:255      |
|250    Complete BUSCOs (C)                       |
|236    Complete and single-copy BUSCOs (S)       |
|14     Complete and duplicated BUSCOs (D)        |
|5      Fragmented BUSCOs (F)                     |
|0      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:80.6%[S:79.5%,D:1.1%],F:4.9%,M:14.5%,n:13335   |
|10743  Complete BUSCOs (C)                       |
|10595  Complete and single-copy BUSCOs (S)       |
|148    Complete and duplicated BUSCOs (D)        |
|652    Fragmented BUSCOs (F)                     |
|1940   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------

```

### Phase Assembly 2 with my Juicebox split of XY
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/03_PhaseAndMeAssembly2

ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta
echo "ml miniconda3; source activate busco5_env ; busco -i PGA_assembly.fasta -o PGA_assembly2Busco -m geno --auto-lineage-euk -c 35 -f " >busco.sh
python ../makeSLURMs.py 1 busco.sh
sbatch busco_0.sub

--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:98.0%[S:92.5%,D:5.5%],F:2.0%,M:0.0%,n:255      |
|250    Complete BUSCOs (C)                       |
|236    Complete and single-copy BUSCOs (S)       |
|14     Complete and duplicated BUSCOs (D)        |
|5      Fragmented BUSCOs (F)                     |
|0      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:80.6%[S:79.5%,D:1.1%],F:4.9%,M:14.5%,n:13335   |
|10744  Complete BUSCOs (C)                       |
|10596  Complete and single-copy BUSCOs (S)       |
|148    Complete and duplicated BUSCOs (D)        |
|652    Fragmented BUSCOs (F)                     |
|1939   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------

```
Looked at the full table for both datasets above.  All BUSCO genes are on the pseudomolecules.

### After polishing with pilon
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/04_PilonPolishing
ln -s ../../13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta
ml miniconda3; source activate busco5_env ; busco -i BisonbisonGenome.fasta -o BisonbisonGenome -m geno --auto-lineage-euk -c 35 -f --augustus



## Results without augustus
--------------------------------------------------
 |Results from generic domain eukaryota_odb10      |
 --------------------------------------------------
 |C:97.7%[S:92.2%,D:5.5%],F:2.4%,M:0.1%,n:255      |
 |249    Complete BUSCOs (C)                       |
 |235    Complete and single-copy BUSCOs (S)       |
 |14     Complete and duplicated BUSCOs (D)        |
 |6      Fragmented BUSCOs (F)                     |
 |0      Missing BUSCOs (M)                        |
 |255    Total BUSCO groups searched               |
 --------------------------------------------------

 --------------------------------------------------
 |Results from dataset cetartiodactyla_odb10       |
 --------------------------------------------------
 |C:81.1%[S:80.0%,D:1.1%],F:4.9%,M:14.0%,n:13335   |
 |10819  Complete BUSCOs (C)                       |
 |10668  Complete and single-copy BUSCOs (S)       |
 |151    Complete and duplicated BUSCOs (D)        |
 |648    Fragmented BUSCOs (F)                     |
 |1868   Missing BUSCOs (M)                        |
 |13335  Total BUSCO groups searched               |
 --------------------------------------------------

```


### After second polish with Pilon long reads
```

/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/06_PilonPolishLong2
cp  ../04_PilonPolishing/busco_0.sub .
ln -s ../04_PilonPolishing/busco_downloads/
ln -s ../../28_NanopolishPolishing/LongRead2PolishedBisonGenome.fasta


ml miniconda3; source activate busco5_env ; busco -i LongRead2PolishedBisonGenome.fasta -o BisonbisonGenomeLong2 -m geno --auto-lineage-euk -c 35 -f --long --augustus

--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:97.7%[S:96.5%,D:1.2%],F:0.8%,M:1.5%,n:255      |
|249    Complete BUSCOs (C)                       |
|246    Complete and single-copy BUSCOs (S)       |
|3      Complete and duplicated BUSCOs (D)        |
|2      Fragmented BUSCOs (F)                     |
|4      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:72.3%[S:71.6%,D:0.7%],F:3.1%,M:24.6%,n:13335   |
|9636   Complete BUSCOs (C)                       |
|9542   Complete and single-copy BUSCOs (S)       |
|94     Complete and duplicated BUSCOs (D)        |
|413    Fragmented BUSCOs (F)                     |
|3286   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------

cetartiodactyla scores decline significantly.  
```


### After 1 round long read and 1 round RNA polishing
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/07_RNAPolish
ln -s ../../30_PolishAllRNA/FixedRNAPolishedBisonGenome.fasta
cp ../06_PilonPolishLong2/busco_0.sub .
ln -s ../04_PilonPolishing/busco_downloads/

ml miniconda3; source activate busco5_env ; busco -i FixedRNAPolishedBisonGenome.fasta -o BisonbisonGenomeLong1RNA1 -m geno --auto-lineage-euk -c 35 -f --long --augustus
--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:98.5%[S:97.3%,D:1.2%],F:0.4%,M:1.1%,n:255      |
|251    Complete BUSCOs (C)                       |
|248    Complete and single-copy BUSCOs (S)       |
|3      Complete and duplicated BUSCOs (D)        |
|1      Fragmented BUSCOs (F)                     |
|3      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:84.8%[S:84.1%,D:0.7%],F:1.7%,M:13.5%,n:13335   |
|11316  Complete BUSCOs (C)                       |
|11217  Complete and single-copy BUSCOs (S)       |
|99     Complete and duplicated BUSCOs (D)        |
|224    Fragmented BUSCOs (F)                     |
|1795   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------



#Decided to compare this with BUSCO fixed genome , so running mammalia_odb10 at a later date
```


## After 1 round long read and 1 round Hic single end polishing
```
ln -s ../../27_PolishAgain/HICPolishBisonbisonGenome.fasta
cp ../07_RNAPolish/busco_0.sub .
ln -s ../04_PilonPolishing/busco_downloads/

ml miniconda3; source activate busco5_env ; busco -i HICPolishBisonbisonGenome.fasta -o BisonbisonGenomeLong1HIC1 -m geno --auto-lineage-euk -c 35 -f --long --augustus
--------------------------------------------------
|Results from generic domain eukaryota_odb10      |
--------------------------------------------------
|C:97.7%[S:96.5%,D:1.2%],F:0.8%,M:1.5%,n:255      |
|249    Complete BUSCOs (C)                       |
|246    Complete and single-copy BUSCOs (S)       |
|3      Complete and duplicated BUSCOs (D)        |
|2      Fragmented BUSCOs (F)                     |
|4      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:72.3%[S:71.6%,D:0.7%],F:3.1%,M:24.6%,n:13335   |
|9636   Complete BUSCOs (C)                       |
|9542   Complete and single-copy BUSCOs (S)       |
|94     Complete and duplicated BUSCOs (D)        |
|413    Fragmented BUSCOs (F)                     |
|3286   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------
```


### Busco on the mikado prepared proteins -- find the good buscos
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/09_MikadoProteinPrediction

ln -s ../../22_mikado/mikado_prepared.gtf
ln -s ../../22_mikado/FixedRNAPolishedBisonGenome.fasta
gffread -g  FixedRNAPolishedBisonGenome.fasta mikado_prepared.gtf -y mikado_prepared_Proteins.fasta


ml purge;ml miniconda3; source activate busco5_env ; busco -i mikado_prepared_Proteins.fasta -o H_schachtii_Proteins.Busco -m prot --auto-lineage-euk  -c 35 -f
```

grabbing all missing buscos
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/09_MikadoProteinPrediction/cetartiodactyla_Proteins.Busco/run_cetartiodactyla_odb10
cdbfasta ../../busco_downloads/lineages/cetartiodactyla_odb10/ancestral                                                                                                                      
less missing_busco_list.tsv |awk 'substr($1,1,1)!="#"' |cdbyank ../../busco_downloads/lineages/cetartiodactyla_odb10/ancestral.cidx > ../../cetartiodactylaMissing.fasta

/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/09_MikadoProteinPrediction/eukaryota_Proteins.Busco/run_eukaryota_odb10
cdbfasta ../../busco_downloads/lineages/eukaryota_odb10/ancestral
less missing_busco_list.tsv |awk 'substr($1,1,1)!="#"' |cdbyank ../../busco_downloads/lineages/eukaryota_odb10/ancestral.cidx > ../../eukaryotaMissing.fasta


/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/09_MikadoProteinPrediction/H_schachtii_Proteins.Busco/run_mammalia_odb10
cdbfasta ../../busco_downloads/lineages/mammalia_odb10/ancestral
less missing_busco_list.tsv |awk 'substr($1,1,1)!="#"' |cdbyank ../../busco_downloads/lineages/mammalia_odb10/ancestral.cidx > ../../mammaliaMissing.fasta
```

### Busco on the mikado prediction
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/11_ActualMikadoPrediction_UnmanipulatedforBusco

ln -s ../../22_mikado/Collapsedmikadoloci.proteins.fasta
ml purge;ml miniconda3; source activate busco5_env ; busco -i Collapsedmikadoloci.proteins.fasta -o Proteins.Busco -m prot --auto-lineage-euk  -c 35 -f
--------------------------------------------------
|Results from dataset eukaryota_odb10             |
--------------------------------------------------
|C:96.1%[S:74.1%,D:22.0%],F:3.1%,M:0.8%,n:255     |
|245    Complete BUSCOs (C)                       |
|189    Complete and single-copy BUSCOs (S)       |
|56     Complete and duplicated BUSCOs (D)        |
|8      Fragmented BUSCOs (F)                     |
|2      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:82.5%[S:60.4%,D:22.1%],F:4.3%,M:13.2%,n:13335  |
|10994  Complete BUSCOs (C)                       |
|8050   Complete and single-copy BUSCOs (S)       |
|2944   Complete and duplicated BUSCOs (D)        |
|573    Fragmented BUSCOs (F)                     |
|1768   Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------
```

### BUSCO modified genome genome mode
```
eukaryota_odb10
C:98.1%[S:96.9%,D:1.2%],F:0.8%,M:1.1%,n:255
250     Complete BUSCOs (C)
247     Complete and single-copy BUSCOs (S)
3       Complete and duplicated BUSCOs (D)
2       Fragmented BUSCOs (F)
3       Missing BUSCOs (M)
255     Total BUSCO groups searched

Cetartiodactyla_odb10
C:85.8%[S:85.1%,D:0.7%],F:1.7%,M:12.5%,n:13335
11443   Complete BUSCOs (C)
11345   Complete and single-copy BUSCOs (S)
98      Complete and duplicated BUSCOs (D)
231     Fragmented BUSCOs (F)
1661    Missing BUSCOs (M)
13335   Total BUSCO groups searched

Mammalia_odb10
C:89.0%[S:88.3%,D:0.7%],F:2.2%,M:8.8%,n:9226
8220    Complete BUSCOs (C)
8151    Complete and single-copy BUSCOs (S)
69      Complete and duplicated BUSCOs (D)
200     Fragmented BUSCOs (F)
806     Missing BUSCOs (M)
9226    Total BUSCO groups searched
```
### NCBI published genome -- annotation
```
--------------------------------------------------
|Results from dataset eukaryota_odb10             |
--------------------------------------------------
|C:96.9%[S:67.5%,D:29.4%],F:2.7%,M:0.4%,n:255     |
|247    Complete BUSCOs (C)                       |
|172    Complete and single-copy BUSCOs (S)       |
|75     Complete and duplicated BUSCOs (D)        |
|7      Fragmented BUSCOs (F)                     |
|1      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

mammalia_odb10
C:93.9%[S:62.3%,D:31.6%],F:2.8%,M:3.3%,n:9226
8671    Complete BUSCOs (C)
5752    Complete and single-copy BUSCOs (S)
2919    Complete and duplicated BUSCOs (D)
258     Fragmented BUSCOs (F)
297     Missing BUSCOs (M)
9226    Total BUSCO groups searched

Cetartiodactyla_odb10
C:95.5%[S:64.4%,D:31.1%],F:2.5%,M:2.0%,n:13335
12724   Complete BUSCOs (C)
8583    Complete and single-copy BUSCOs (S)
4141    Complete and duplicated BUSCOs (D)
334     Fragmented BUSCOs (F)
277     Missing BUSCOs (M)
13335   Total BUSCO groups searched

```

### Second mikado run
```


mammalia_odb10
C:95.0%[S:7.5%,D:87.5%],F:1.7%,M:3.3%,n:9226
8764    Complete BUSCOs (C)
692     Complete and single-copy BUSCOs (S)
8072    Complete and duplicated BUSCOs (D)
157     Fragmented BUSCOs (F)
305     Missing BUSCOs (M)
9226    Total BUSCO groups searched

eukaryota_odb10 -- 2/3 missing buscos are not found in the cetartiodactyla clade, one is short and may have been culled by mikado
C:98.8%[S:0.8%,D:98.0%],F:0.0%,M:1.2%,n:255
 252     Complete BUSCOs (C)
 2       Complete and single-copy BUSCOs (S)
 250     Complete and duplicated BUSCOs (D)
 0       Fragmented BUSCOs (F)
 3       Missing BUSCOs (M)
 255     Total BUSCO groups searched

 Cetartiodactyla_odb10
 C:93.8%[S:9.7%,D:84.1%],F:1.7%,M:4.5%,n:13335
 12499   Complete BUSCOs (C)
 1289    Complete and single-copy BUSCOs (S)
 11210   Complete and duplicated BUSCOs (D)
 229     Fragmented BUSCOs (F)
 607     Missing BUSCOs (M)
 13335   Total BUSCO groups searched

 ```

### All input to mikado round 2, and extracted complete/fragmented buscos
```
ml purge;ml miniconda3; source activate busco5_env ; busco -i test.proteins.fasta --limit 10 -o cetartiodactyla_Proteins.Busco -m prot -l cetartiodactyla_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco --limit 10 -i test.proteins.fasta -o eukaryota_Proteins.Busco -m prot -l eukaryota_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco -i test.proteins.fasta --limit 10 -o mammalia_Proteins.Busco -m prot -l mammalia_odb10  -c 36 -f


--------------------------------------------------
|Results from dataset mammalia_odb10              |
--------------------------------------------------
|C:96.9%[S:2.5%,D:94.4%],F:1.0%,M:2.1%,n:9226     |
|8939   Complete BUSCOs (C)                       |
|228    Complete and single-copy BUSCOs (S)       |
|8711   Complete and duplicated BUSCOs (D)        |
|92     Fragmented BUSCOs (F)                     |
|195    Missing BUSCOs (M)                        |
|9226   Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset eukaryota_odb10             |
--------------------------------------------------
|C:99.2%[S:0.4%,D:98.8%],F:0.0%,M:0.8%,n:255      |
|253    Complete BUSCOs (C)                       |
|1      Complete and single-copy BUSCOs (S)       |
|252    Complete and duplicated BUSCOs (D)        |
|0      Fragmented BUSCOs (F)                     |
|2      Missing BUSCOs (M)                        |
|255    Total BUSCO groups searched               |
--------------------------------------------------

--------------------------------------------------
|Results from dataset cetartiodactyla_odb10       |
--------------------------------------------------
|C:96.1%[S:3.3%,D:92.8%],F:1.0%,M:2.9%,n:13335    |
|12819  Complete BUSCOs (C)                       |
|441    Complete and single-copy BUSCOs (S)       |
|12378  Complete and duplicated BUSCOs (D)        |
|134    Fragmented BUSCOs (F)                     |
|382    Missing BUSCOs (M)                        |
|13335  Total BUSCO groups searched               |
--------------------------------------------------

```

### Mikado round 3 with buscos
```
ml purge;ml miniconda3; source activate busco5_env ; busco -i mikado.loci_proteins.fasta -o cetartiodactyla_Proteins.Busco -m prot -l cetartiodactyla_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco  -i mikado.loci_proteins.fasta -o eukaryota_Proteins.Busco -m prot -l eukaryota_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco -i mikado.loci_proteins.fasta -o mammalia_Proteins.Busco -m prot -l mammalia_odb10  -c 36 -f

cetartiodactyla_odb10
C:91.8%[S:88.4%,D:3.4%],F:1.7%,M:6.5%,n:13335
 12250   Complete BUSCOs (C)
 11794   Complete and single-copy BUSCOs (S)
 456     Complete and duplicated BUSCOs (D)
 226     Fragmented BUSCOs (F)
 859     Missing BUSCOs (M)
 13335   Total BUSCO groups searched

eukaryota_odb10
C:98.8%[S:89.4%,D:9.4%],F:0.4%,M:0.8%,n:255
252     Complete BUSCOs (C)
228     Complete and single-copy BUSCOs (S)
24      Complete and duplicated BUSCOs (D)
1       Fragmented BUSCOs (F)
2       Missing BUSCOs (M)
255     Total BUSCO groups searched

mammalia_odb10
C:93.2%[S:88.3%,D:4.9%],F:1.8%,M:5.0%,n:9226
8605    Complete BUSCOs (C)
8150    Complete and single-copy BUSCOs (S)
455     Complete and duplicated BUSCOs (D)
163     Fragmented BUSCOs (F)
458     Missing BUSCOs (M)
9226    Total BUSCO groups searched
```

### Manually integrating the correct buscos
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/18_ManualFixMikadoRound3

ml purge;ml miniconda3; source activate busco5_env ; busco -i FinalGenePrediction_proteins.fasta -o cetartiodactyla_Proteins.Busco -m prot -l cetartiodactyla_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco  -i FinalGenePrediction_proteins.fasta -o eukaryota_Proteins.Busco -m prot -l eukaryota_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco -i FinalGenePrediction_proteins.fasta -o mammalia_Proteins.Busco -m prot -l mammalia_odb10  -c 36 -f


cetartiodactyla_odb10
C:96.2%[S:78.5%,D:17.7%],F:1.0%,M:2.8%,n:13335
12820   Complete BUSCOs (C)
10466   Complete and single-copy BUSCOs (S)
2354    Complete and duplicated BUSCOs (D)
133     Fragmented BUSCOs (F)
382     Missing BUSCOs (M)
13335   Total BUSCO groups searched

eukyarota_odb10
C:99.2%[S:49.8%,D:49.4%],F:0.0%,M:0.8%,n:255
253     Complete BUSCOs (C)
127     Complete and single-copy BUSCOs (S)
126     Complete and duplicated BUSCOs (D)
0       Fragmented BUSCOs (F)
2       Missing BUSCOs (M)
255     Total BUSCO groups searched

mammalia_odb10
C:96.9%[S:71.9%,D:25.0%],F:1.0%,M:2.1%,n:9226
8939    Complete BUSCOs (C)
6630    Complete and single-copy BUSCOs (S)
2309    Complete and duplicated BUSCOs (D)
93      Fragmented BUSCOs (F)
194     Missing BUSCOs (M)
9226    Total BUSCO groups searched
```
### Redoing mikado round 2 with fixed busco genes (few hundred buscos were missing the gene category)
```

cetartiodactyla_odb10
C:91.9%[S:88.5%,D:3.4%],F:1.7%,M:6.4%,n:13335
12249   Complete BUSCOs (C)
11795   Complete and single-copy BUSCOs (S)
454     Complete and duplicated BUSCOs (D)
222     Fragmented BUSCOs (F)
864     Missing BUSCOs (M)
13335   Total BUSCO groups searched

eukaryota_odb10
C:98.8%[S:89.4%,D:9.4%],F:0.4%,M:0.8%,n:255
252     Complete BUSCOs (C)
228     Complete and single-copy BUSCOs (S)
24      Complete and duplicated BUSCOs (D)
1       Fragmented BUSCOs (F)
2       Missing BUSCOs (M)
255     Total BUSCO groups searched

mammalia_odb10
C:93.2%[S:88.3%,D:4.9%],F:1.7%,M:5.1%,n:9226
8604    Complete BUSCOs (C)
8148    Complete and single-copy BUSCOs (S)
456     Complete and duplicated BUSCOs (D)
161     Fragmented BUSCOs (F)
461     Missing BUSCOs (M)
9226    Total BUSCO groups searched
```

### Manual clustering of mRNAs to genes -- busco for primary longest transcripts and all transcripts
```
ml purge;ml miniconda3; source activate busco5_env ; busco -i FinalBisonAnnot_proteins.fasta -o cetartiodactyla_Proteins.Busco -m prot -l cetartiodactyla_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco  -i FinalBisonAnnot_proteins.fasta -o eukaryota_Proteins.Busco -m prot -l eukaryota_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco -i FinalBisonAnnot_proteins.fasta -o mammalia_Proteins.Busco -m prot -l mammalia_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco -i Primary_FinalBisonAnnot_proteins.fasta -o cetartiodactyla_Proteins.BuscoPrimary -m prot -l cetartiodactyla_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco  -i Primary_FinalBisonAnnot_proteins.fasta -o eukaryota_Proteins.BuscoPrimary -m prot -l eukaryota_odb10  -c 36 -f
ml purge;ml miniconda3; source activate busco5_env ; busco -i Primary_FinalBisonAnnot_proteins.fasta -o mammalia_Proteins.BuscoPrimary -m prot -l mammalia_odb10  -c 36 -f




```
