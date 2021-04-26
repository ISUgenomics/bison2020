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
```

### Phase Assembly 1
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/02_PhaseGenomicsAssembly1
ln -s ../../04_Synteny/PGA_assembly.fasta

echo "ml miniconda3; source activate busco5_env ; busco -i PGA_assembly.fasta -o PGA_assembly1Busco -m geno --auto-lineage-euk -c 35 -f " >busco.sh
python ../makeSLURMs.py 1 busco.sh
sbatch busco_0.sub
```

### Phase Assembly 2 with my Juicebox split of XY
```
/work/gif/remkv6/Olsen/Bison/09_BUSCOComparisons/03_PhaseAndMeAssembly2

ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta
echo "ml miniconda3; source activate busco5_env ; busco -i PGA_assembly.fasta -o PGA_assembly2Busco -m geno --auto-lineage-euk -c 35 -f " >busco.sh
python ../makeSLURMs.py 1 busco.sh
sbatch busco_0.sub
```
