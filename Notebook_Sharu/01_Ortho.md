## Orthofinder
Use orthofinder with protein sequences from 16 species to make a species tree
* Nova: /work/gif3/sharu/Olsen_Bison2020/01_Ortho/

```bash
* /work/gif3/sharu/Olsen_Bison2020/01_Ortho/proteins/
## elk, cattle and bison sequences from Rick: 
/work/gif4/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet/ReadyFastaSeqs
## Softlink the files
* Bison bison (bison)
    * ln -s /work/gif4/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet/ReadyFastaSeqs/RTGBison_proteins.fasta .
* Bos taurus (cattle)
    * ln -s /work/gif4/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet/ReadyFastaSeqs/BosTaurs_proteins.fasta .
* Cervus canadensis(elk)
    * ln -s /work/gif4/gif/remkv6/Olsen/Bison/43_Orthofinder_FinalGeneSet/ReadyFastaSeqs/RTGElk_proteins.fasta .

## Other sequences from ncbi:  ## wget 
* Bubalis bubalis (water buffalo)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/019/923/935/GCF_019923935.1_NDDB_SH_1/GCF_019923935.1_NDDB_SH_1_protein.faa.gz
* Ovis aries (sheep)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/772/045/GCF_016772045.2_ARS-UI_Ramb_v3.0/GCF_016772045.2_ARS-UI_Ramb_v3.0_protein.faa.gz
* Capra hircus (goat)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/704/415/GCF_001704415.2_ARS1.2/GCF_001704415.2_ARS1.2_protein.faa.gz
* Muntiacus reevesi (reeves muntjac)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/963/930/625/GCF_963930625.1_mMunRee1.1/GCF_963930625.1_mMunRee1.1_protein.faa.gz
* Phacochoerus africanus (common warthog)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/906/955/GCF_016906955.1_ROS_Pafr_v1/GCF_016906955.1_ROS_Pafr_v1_protein.faa.gz
* Sus scrofa (pig)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/003/025/GCF_000003025.6_Sscrofa11.1/GCF_000003025.6_Sscrofa11.1_protein.faa.gz
* Camelus dromedarius (dromedary camel)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/036/321/535/GCF_036321535.1_mCamDro1.pat/GCF_036321535.1_mCamDro1.pat_protein.faa.gz
* Hippopotamus amphibius kiboko (Hippopotamus)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/030/028/045/GCF_030028045.1_mHipAmp2.hap2/GCF_030028045.1_mHipAmp2.hap2_protein.faa.gz
* Tursiops truncatus (common bottlenose dolphin)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/011/762/595/GCF_011762595.1_mTurTru1.mat.Y/GCF_011762595.1_mTurTru1.mat.Y_protein.faa.gz
* Eschrichtius robustus (grey whale)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/028/021/215/GCF_028021215.1_mEscRob2.pri/GCF_028021215.1_mEscRob2.pri_protein.faa.gz
* Equus asinus (donkey)
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/077/325/GCF_016077325.2_ASM1607732v2/GCF_016077325.2_ASM1607732v2_protein.faa.gz
# no proteins on ncbi
* Catagonus wagneri (Chacoan peccary)
    *  https://www.uniprot.org/proteomes/UP000694540
* Tragulus kanchil (Lesser mouse-deer) 
    * Make annotations

```

#### Get Mouse-Deer annotation
* /work/gif3/sharu/Olsen_Bison2020/01_Ortho/MouseDeer
```bash
## Anotation
ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/CleanGCA_022376925.1_ASM2237692v1_genomic.fna .
git clone git@github.com:Gaius-Augustus/Augustus.git

busco_augustus.sh
git clone https://github.com/Gaius-Augustus/Augustus.git
cd Augustus;
cp -rf /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/augustus-3.3.2-rtcnsefyulxnfscwgpwi5tc7civqwvsq/bin/ .
cd scripts
cp -rf  /opt/rit/spack-app/linux-rhel7-x86_64/gcc-4.8.5/braker-2.1.2-75wblifp2zieps5rf7tzp7ajcwvzo2oz/cfg/ .


BUSCO run complete. Get a consensus gff by concatinating all gff files in augustus output directory.
# Fix gff format
Make a copy as backup gff files
## There are more than 9 fields in the gff, join them all into the 9th field
## Replace all tabs with "=" in 9th column and after
for f in *gff; do awk -F'\t' 'BEGIN { OFS="\t" } {if (NF > 9) {for (i = 10; i <= NF; i++) {$9 = $9 "=" $i} NF = 9} print }' "$f" > tmp && mv tmp "$f"; done
## Replace gene name everywhere, fix files.
for f in *.gff; do awk -F'\t' 'BEGIN{OFS="\t"}{base=FILENAME;sub(/\.gff$/,"",base);if($3=="gene"){match($9,/[^=;]+$/,a);gene=a[0]}gsub(gene,base,$9);gsub(/;=/,";",$9);sub(/;$/,"",$9);gsub(/"/,"",$9);print}' "$f" > "${f%.gff}.fixed.gff"; done
## Concat all
 cat *.fixed.gff > all.gff       
## If column 3 is "transcript", change it to "mRNA"
awk -F'\t' 'BEGIN { OFS="\t" } {if ($3 == "transcript") {$3 = "mRNA"} print}' all.gff > step1.gff 
## Fix gene and mRNA ID and mRNA parent
awk -F'\t' 'BEGIN{OFS="\t"}{if($3=="gene"){gene_id=$9;$9="ID="gene_id}else if($3=="mRNA"){mRNA_id=$9;$9="ID="mRNA_id";Parent="gene_id}print}' step1.gff  > step2.gff 
## Fix CDS Parent - replace transcript_id with Parent
awk -F'\t' 'BEGIN{OFS="\t"}{gsub(/transcript_id=/, "Parent=", $9); print}' step2.gff > step3.gff
Make a copy and save as:
/work/gif3/sharu/Olsen_Bison2020/01_Ortho/MouseDeer/OutBusco_GCA_022376925/run_eukaryota_odb10/augustus_output/consensus.gff
```

#### Make Protein
* /work/gif3/sharu/Olsen_Bison2020/01_Ortho/MouseDeer

```bash
ml gffread
gffread OutBusco_GCA_022376925/run_eukaryota_odb10/augustus_output/consensus.gff -g CleanGCA_022376925.1_ASM2237692v1_genomic.fna -y GCA_022376925.1_proteins.fasta

/work/gif3/sharu/Olsen_Bison2020/01_Ortho/proteins
ln -s ../MouseDeer/GCA_022376925.1_proteins.fasta .

```

#### Run Orthofinder

```bash
module purge
module load orthofinder
module load diamond
orthofinder -t 36 -S diamond -n ortho_diamond -f proteins


##Error due to dots in protein sequence. Find which file, Remove dots.
sed -i '/^>/! s/\.//g' GCA_022376925.1_proteins.fasta

#Ortho Results:
/work/gif3/sharu/Olsen_Bison2020/01_Ortho/proteins/OrthoFinder/Results_ortho_diamond_2/

##SpeciesTree
(Tragulus_kanchil:0.0792315,(((Cervus_canadensis:0.0282361,Muntiacus_reevesi:0.00468691)N4:0.00721194,((Capra_hircus:0.00489474,Ovis_aries:0.00197958)N8:0.00781832,((Bos_taurus:0.0022631,Bison_bison:0.0130542)N13:0.00480848,Bubalis_bubalis:0.00500939)N9:0.00559682)N5:0.00453216)N2:0.0142291,((((Sus_scrofa:0.00549105,Phacochoerus_africanus:0.00478437)N14:0.0134549,Catagonus_wagneri:0.0207497)N10:0.0156279,(Camelus_dromedarius:0.0203767,Equus_asinus:0.0346058)N11:0.00588529)N6:0.0054164,((Tursiops_truncatus:0.00909087,Eschrichtius_robustus:0.00910948)N12:0.0137518,Hippopotamus_amphibius)N7:0.00549783)N3:0.0121426)N1:0.0792315)N0;

BosTaurs_proteins.fasta                       Bos taurus (cattle)
GCF_016772045.2_ARS-UI_Ramb_v3.0_protein.faa  Ovis aries (sheep)
GCF_963930625.1_mMunRee1.1_protein.faa        Muntiacus reevesi (reeves muntjac)
GCA_022376925.1_proteins.fasta                Tragulus kanchil (Lesser mouse-deer) 
GCF_016906955.1_ROS_Pafr_v1_protein.faa       Phacochoerus africanus (common warthog)
GCF_000003025.6_Sscrofa11.1_protein.faa       Sus scrofa (pig)
GCF_019923935.1_NDDB_SH_1_protein.faa         Bubalis bubalis (water buffalo)
RTGBison_proteins.fasta                       Bison bison (bison)
GCF_001704415.2_ARS1.2_protein.faa            Capra hircus (goat)
GCF_028021215.1_mEscRob2.pri_protein.faa      Eschrichtius robustus (grey whale)
RTGElk_proteins.fasta                         Cervus canadensis (elk)
GCF_011762595.1_mTurTru1.mat.Y_protein.faa    Tursiops truncatus (common bottlenose dolphin)
GCF_030028045.1_mHipAmp2.hap2_protein.faa     Hippopotamus amphibius kiboko (Hippopotamus)
uniprotkb_proteome_UP000694540                Catagonus wagneri (Chacoan peccary)
GCF_016077325.2_ASM1607732v2_protein.faa      Equus asinus (donkey)
GCF_036321535.1_mCamDro1.pat_protein.faa      Camelus dromedarius (dromedary camel)

```

###### Run orthofinder again
With mousedeer annotation
* /work/gif3/sharu/Olsen_Bison2020/01_Ortho/

```bash
proteins/
ln -s  /work/gif3/masonbrink/Olsen/01_Bison/10_MouseDeerGenomeAndAnnotation/EVM.out.gff3.check.pep
01_Ortho/
orthofinder -t 36 -S diamond -n diamond_deer -f proteins

Results in: /work/gif3/sharu/Olsen_Bison2020/01_Ortho/proteins/OrthoFinder/Results_diamond_deer

EVM.out.gff3.check Tragulus kanchil (Lesser mouse-deer) 

#Species_Tree/SpeciesTree_rooted_node_labels.txt modify names
(Tragulus_kanchil:0.0430176,(((Hippopotamus_amphibius:0.03578,(Tursiops_truncatus:0.0271153,Eschrichtius_robustus:0.0197654)N8:0.0215875)N4:0.00865564,((Camelus_dromedarius:0.0468964,Equus_asinus:0.0688338)N9:0.00914957,(Catagonus_wagneri:0.0424146,(Sus_scrofa:0.00957953,Phacochoerus_africanus:0.00908337)N13:0.0255132)N10:0.0261284)N5:0.00970458)N2:0.0192311,((Cervus_canadensis:0.0505771,Muntiacus_reevesi:0.0120069)N6:0.0141793,((Bubalis_bubalis:0.00971942,(Bos_taurus:0.0054422,Bison_bison:0.0661782)N14:0.00902045)N11:0.00963011,(Ovis_aries:0.00592216,Capra_hircus:0.00778729)N12:0.0134023)N7:0.00819314)N3:0.024186)N1:0.0430176)N0;
```


iTOL annotation file -- added by Rick
```
DATASET_COLORSTRIP
SEPARATOR	TAB
DATASET_LABEL	Clade Labels
COLOR	#ff0000
STRIP_WIDTH	30
MARGIN	5
BORDER_WIDTH	1
BORDER_COLOR	#000000
SHOW_INTERNAL	1
LEGEND_TITLE	Taxonomic Group
LEGEND_SHAPES	1	1	1	1	1
LEGEND_COLORS	#8B4513	#FF6347	#FFD700	#228B22	#DAA520
LEGEND_LABELS	Ruminantia	Tylopoda	Suina	Perissodactyla	Whippomorpha
DATA
Tragulus_kanchil	#8B4513
Muntiacus_reevesi	#8B4513
Cervus_canadensis	#8B4513
Capra_hircus	#8B4513
Ovis_aries	#8B4513
Bos_taurus	#8B4513
Bison_bison	#8B4513
Bubalis_bubalis	#8B4513
Camelus_dromedarius	#FF6347
Sus_scrofa	#FFD700
Phacochoerus_africanus	#FFD700
Catagonus_wagneri	#FFD700
Equus_asinus	#228B22
Hippopotamus_amphibius	#DAA520
Eschrichtius_robustus	#DAA520
Tursiops_truncatus	#DAA520
```
