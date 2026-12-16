# run ntsynt to get a better visualization of genomic differences


### Installation
```
ml micromamba
micromamba create -n ntsynt
micromamba activate ntsynt
micromamba install -c bioconda -c conda-forge ntsynt
```

### Run on the three versions of bison
```
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt

ln -s ../BuscoFixedChrs.fasta
ln -s ../02_OppenheimerBison/RenamedOppenheimerBison.fasta
ln -s ../01_StroupeBison/RenamedStroupeBison.fasta

sed 's/Chromosome_/Chr_/g' Mas.fasta |sed 's/_pilon//g' >Masonbrink
ln -s Opp.fasta Oppenheimer
ln -s Str.fasta Stroupe
micromamba activate ntsynt

echo "ntSynt RenamedStroupeBison.fasta BuscoFixedChrs.fasta RenamedOppenheimerBison.fasta -d 1" >ntsynt.sh
```

### Run ntsyntviz
```
micromamba activate ntsyntviz
ntsynt_viz.py --blocks ntSynt.k24.w1000.synteny_blocks.tsv --fais Mas.fasta.fai Opp.fasta.fai Str.fasta.fai --normalize --no-arrow --target-genome Mas.fasta
```

### Run on elk bison and cattle
```
micromamba activate ntsynt

ntSynt B.bison C.canadensis B.taurus -d 4

micromamba activate ntsyntviz
ntsynt_viz.py --blocks ntSynt.k24.w1000.synteny_blocks.tsv --fais B.bison.fai B.taurus.fai C.canadensis.fai --normalize --no-arrow --target-genome B.bison
```


### Test on duplication
```
ntSynt CP168616.179000000.fasta          NC_052179.1141000000.fasta  NC_080188.130000000.fasta  NC_090827.175000000.fasta Chromosome_065000000.fasta         JAIOJX010000025.1138000000.fasta  NC_056059.172000000.fasta   NC_087436.160000000.fasta  PVHT020000886.129000000.fasta Chromosome_06_pilon45000000.fasta  NC_037333.171000000.fasta         NC_059163.144000000.fasta   NC_087436.183000000.fasta  PVHT020000886.16000000.fasta CP071559.156000000.fasta           NC_047038.175000000.fasta         NC_062553.155000000.fasta   NC_089270.141000000.fasta -d 5
```




# Run ntsynt on chromosomes with duplication for all species ls
