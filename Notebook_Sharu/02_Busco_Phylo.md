* Nova: /work/gif3/sharu/Olsen_Bison2020/02_Busco_Phylo/

### Softlink files
```bash
/work/gif3/sharu/Olsen_Bison2020/02_Busco_Phylo/genomes/

for f in /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/Clean*.fna ; do ln -s $f . ; done
ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/FinalBisonGenome.fasta
ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/CervusCanadensisGenomeSoftmasked.fa
ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/CattleGenome.fasta
```
### Run BUSCO
```bash
runBUSCO.sh $f eukaryota_odb10
```

### Extract busco genes

```bash
## find all the “complete” BUSCO genes
for file in $(find . -name "full_table.tsv"); do grep -v "^#" ${file} | awk '$2=="Complete" {print $1}' >> complete_busco_ids.txt; done
## filter out the complete BUSCOs that are only present less than 3 genomes
sort complete_busco_ids.txt |uniq -c > complete_busco_ids_with_counts.txt
awk '$NF > 2 {print $2}' complete_busco_ids_with_counts.txt > final_busco_ids.txt

##copy the genes (both nucleotides and amino acids) to different directory, give unique identifiers
mkdir -p busco_aa
mkdir -p busco_nt
for dir in $(find . -type d -name "single_copy_busco_sequences"); do \
  sppname=$(basename $(dirname $dir)|cut -f 2-3 -d "_" | sed 's/_/ /g'); \
  abbrv=$(echo $sppname | sed 's/\(\w\w\w\)\w*\( \|$\)/\1/g') \
  for file in ${dir}/*.faa; do \
    cp $file busco_aa/${abbrv}_${file} \
    sed -i 's/^>/>'${abbrv}'|/g' busco_aa/${abbrv}_${file} \
	cut -f 1 -d ":" busco_aa/${abbrv}_${file} | tr '[:lower:]' '[:upper:]' > busco_aa/${abbrv}_${file}.1 \
	mv busco_aa/${abbrv}_${file}.1 busco_aa/${abbrv}_${file} \
  done \
  for file in ${dir}/*.fna; do \
    cp $file busco_nt/${abbrv}_${file} \
    sed -i 's/^>/>'${abbrv}'|/g' busco_nt/${abbrv}_${file} \
	cut -f 1 -d ":" busco_nt/${abbrv}_${file} | tr '[:lower:]' '[:upper:]' > busco_nt/${abbrv}_${file}.1 \
	mv busco_nt/${abbrv}_${file}.1 busco_nt/${abbrv}_${file}  done \
done
```


