# Combine transcriptome annotations with mikado

```
/work/gif/remkv6/Olsen/Bison/22_mikado
cp ~/.conda/pkgs/mikado-2.3.2-py38h803c66d_0/lib/python3.8/site-packages/Mikado/configuration/scoring_files/mammalian.yaml .

#genome
ln -s /work/gif/remkv6/Olsen/Bison/13_Polish/01_SplitBadONES/01_Splitter/BisonbisonGenome.fasta

#transcriptome assemblies
ln -s ../14_AlignRelatedSpecies/BosTaurusProteins.fastadir/BosTaurusGthreader.gff
ln -s ../14_AlignRelatedSpecies/ElkProteins.fastadir/ElkGthreader.gff

#portcullis splicing junctions
 ln -s ../20_Portcullis/portcullis_out/3-filt/portcullis_filtered.pass.junctions.bed


vi PrelimTest.LIST
###############################################################################
BisonbisonGenome.FilteredTrinity5k.gff3 Bi      True            False   True    False
bison_strawberry.gtf    AW      False           False   True    False
BosTaurusGthreader.gff  Bo      True    1       False   True    False
ElkGthreader.gff        El      True    1       False   True    False
PrimaryPathRefshannon.gff3      Pr      True            False   True    False
PrimaryPathTrinity.gff3 Tr      True            False   True    False
psiclass_vote.gtf       ps      True            False   True    False
Stringtie.gtf   St      True            False   True    False
###############################################################################


# config script for mikado
################################################################################
cd /work/gif/remkv6/Olsen/Bison/22_mikado
ml miniconda3;source activate mikado


#!/bin/bash
#setup variables
genome="BisonbisonGenome.fasta"
list="PrelimTest.LIST"
#run splice junction prediction
junctions="portcullis_filtered.pass.junctions.bed"
#configure
mikado configure \
   --list $list \
   --reference $genome \
   --mode permissive \
   --scoring mammalian.yaml \
   --junctions $junctions \
     configuration.yaml
#prepare
mikado prepare \
   --json-conf configuration.yaml
#blast db
source deactivate
ml blast-plus
makeblastdb \
   -in MammalianUniprot.fasta \
   -dbtype prot \
   -parse_seqids
#blast
blastx \
  -max_target_seqs 5 \
   -num_threads 35 \
   -query mikado_prepared.fasta \
   -outfmt 5 \
   -db MammalianUniprot.fasta \
   -evalue 0.000001 2> blast.log | sed '/^$/d' > mikado.blast.xml
   blastxml=mikado.blast.xml
   #transdecoder
   ml transdecoder
   TransDecoder.LongOrfs \
      -t mikado_prepared.fasta
   TransDecoder.Predict \
      -t mikado_prepared.fasta \
      --cpu 35
   orfs=$(find $(pwd) -name "mikado_prepared.fasta.transdecoder.bed")
   #serialise

   source activate mikado
   mikado serialise \
      --start-method spawn \
      --procs 35 \
      --blast_targets MammalianUniprot.fasta \
      --json-conf configuration.yaml \
      --xml ${blastxml} \
      --orfs ${orfs}
   #pick
   mikado pick \
      --start-method spawn \
      --procs 35 \
      --json-conf configuration.yaml \
      --subloci-out mikado.subloci.gff3


###################################################################################
```

Cluster the mikado predictions
```
ml cufflinks
gffread -K -HE -M -Q -d dupinfo -g BisonbisonGenome.fasta mikado.loci.gff3 -o Collapsedmikadoloci.gff3 -x Collapsedmikadoloci.transcripts.fasta -y Collapsedmikadoloci.proteins.fasta

This produces peptides with stop codons sometimes, so extracting only the first peptide for each predicted protein.  This was the only protein format orthofinder would accept
less Collapsedmikadoloci.proteins.fasta |awk '{print $1}' |tr "\n" "#" |sed 's/>/\n>/g'  |sed 's/\./\t/3' |sed 's/#/\n/1' |sed 's/\t//g' |sed 's/#//g' |awk 'NR>1' >PrimaryPeptideCollapsedmikadoloci.proteins.fasta

My bison annotation had the fewest percentage of genes assigned to an orthogroup, so lets make a protein set from the mikado.subloci.gff3
#When I add -V this gets rid of the proteins that have internal stop codons, though it is only supposed to ensure a CDS has a start codon.
gffread -K -V -HE -M -Q -d dupinfo -g BisonbisonGenome.fasta mikado.subloci.gff3 -o Collapsedmikadosubloci.gff3 -x Collapsedmikadosubloci.transcripts.fasta -y Collapsedmikadosubloci.proteins.fasta

less Collapsedmikadosubloci.proteins.fasta |awk '{print $1}' |tr "\n" "#" |sed 's/>/\n>/g'  |sed 's/\./\t/3' |sed 's/#/\n/1' |sed 's/\t//g' |sed 's/#//g' |awk 'NR>1' >PrimaryPeptideCollapsedmikadosubloci.proteins.fasta

```
