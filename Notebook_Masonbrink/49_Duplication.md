### Investigation of NOA1 and RE1 gene duplication across related species

* Artiodactyla (even-toed ungulates and whales)
  * Ruminantia 
    * Tragulina -- missing
      * Tragulus kanchil chromosomal
        * wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/376/925/GCA_022376925.1_ASM2237692v1/GCA_022376925.1_ASM2237692v1_genomic.fna.gz
    * Pecora -- present
      * Bison bison
      * Cervus canadensis
      * Bos taurus
      * bubalis bubalis (water buffalo)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/019/923/935/GCF_019923935.1_NDDB_SH_1/GCF_019923935.1_NDDB_SH_1_genomic.fna.gz

      * Ovis aries (sheep)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/772/045/GCF_016772045.2_ARS-UI_Ramb_v3.0/GCF_016772045.2_ARS-UI_Ramb_v3.0_genomic.fna.gz
      * Capra hircus (goat)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/041/735/815/GCA_041735815.1_T2T-goat2.0/GCA_041735815.1_T2T-goat2.0_genomic.fna.gz
      * Muntiacus reevesi (reeves muntjac)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/963/930/625/GCF_963930625.1_mMunRee1.1/GCF_963930625.1_mMunRee1.1_genomic.fna.gz
  * Suina
    * Suidae(pig) -- present
      * Phacochoerus africanus (common warthog)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/906/955/GCF_016906955.1_ROS_Pafr_v1/GCF_016906955.1_ROS_Pafr_v1_genomic.fna.gz
      * Sus scrofa  (pig)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/006/511/355/GCA_006511355.2_NSME_pig_1.2/GCA_006511355.2_NSME_pig_1.2_genomic.fna.gz
    * Tayassuidae (peccaries) -- no matches
      * Catagonus wagneri (Chacoan peccary)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/004/024/745/GCA_004024745.2_CatWag_v2_BIUU_UCD/GCA_004024745.2_CatWag_v2_BIUU_UCD_genomic.fna.gz
  * Tylopoda
    * Camelidae present with extra inversion/transposition
      * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/036/321/535/GCF_036321535.1_mCamDro1.pat/GCF_036321535.1_mCamDro1.pat_genomic.fna.gz
  * Whippormorpha
    * Hippopotamus amphibius kiboko 
      * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/030/028/045/GCF_030028045.1_mHipAmp2.hap2/GCF_030028045.1_mHipAmp2.hap2_genomic.fna.gz
    * Cetacea (whales) -- present
      * Tursiops truncatus (common bottlenose dolphin)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/011/762/595/GCF_011762595.1_mTurTru1.mat.Y/GCF_011762595.1_mTurTru1.mat.Y_genomic.fna.gz
      * Eschrichtius robustus (grey whale)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/028/021/215/GCF_028021215.1_mEscRob2.pri/GCF_028021215.1_mEscRob2.pri_genomic.fna.gz
  * ?? equidae/ denzhou donkey
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/077/325/GCF_016077325.2_ASM1607732v2/GCF_016077325.2_ASM1607732v2_genomic.fna.gz



### Duplication missing from other orders
* Laurasiatheria (superorder)
  * Actiodactyla (even -toed ungulates) -- present
  * Carnivora --  absent
  * Chiroptera (bats) -- absent
  * Eulipotyphla ( hedgehogs, shrews, moles, and others) -- absent
  * Perissodactyla (odd-toed ungulates) -- absent
  * Pholidota (pangolin) -- absent

### Download genomes
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation

wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/376/925/GCA_022376925.1_ASM2237692v1/GCA_022376925.1_ASM2237692v1_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/019/923/935/GCF_019923935.1_NDDB_SH_1/GCF_019923935.1_NDDB_SH_1_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/772/045/GCF_016772045.2_ARS-UI_Ramb_v3.0/GCF_016772045.2_ARS-UI_Ramb_v3.0_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/041/735/815/GCA_041735815.1_T2T-goat2.0/GCA_041735815.1_T2T-goat2.0_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/963/930/625/GCF_963930625.1_mMunRee1.1/GCF_963930625.1_mMunRee1.1_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/906/955/GCF_016906955.1_ROS_Pafr_v1/GCF_016906955.1_ROS_Pafr_v1_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/006/511/355/GCA_006511355.2_NSME_pig_1.2/GCA_006511355.2_NSME_pig_1.2_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/004/024/745/GCA_004024745.2_CatWag_v2_BIUU_UCD/GCA_004024745.2_CatWag_v2_BIUU_UCD_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/036/321/535/GCF_036321535.1_mCamDro1.pat/GCF_036321535.1_mCamDro1.pat_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/030/028/045/GCF_030028045.1_mHipAmp2.hap2/GCF_030028045.1_mHipAmp2.hap2_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/011/762/595/GCF_011762595.1_mTurTru1.mat.Y/GCF_011762595.1_mTurTru1.mat.Y_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/028/021/215/GCF_028021215.1_mEscRob2.pri/GCF_028021215.1_mEscRob2.pri_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/077/325/GCF_016077325.2_ASM1607732v2/GCF_016077325.2_ASM1607732v2_genomic.fna.gz

for f in *gz; do echo "gunzip "$f" &" ;done
```



### run mapping and dotplots
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation
ml miniconda3; source activate dotplotly
ml r-biobase/2.58.0-py310-r42-covicfu

# clean up the fasta headers
for f in *fna; do awk '{print $1}' $f >Clean$f ;done

# run mapping
for f in Clean*fna; do echo "sh runMinimap.sh Chr6Duplicate4Blast.fasta "$f  ;done >>MapDuplicate.sh
for f in *fasta; do echo "sh runMinimap.sh Chr6Duplicate4Blast.fasta "$f  ;done >>MapDuplicate.sh
for f in *fa; do echo "sh runMinimap.sh Chr6Duplicate4Blast.fasta "$f  ;done >>MapDuplicate.sh


# run dotplotly
cd dotplotly/
for f in ../*paf; do ln -s $f;done
for f in *paf; do echo "./pafCoordsDotPlotly.R -i "$f" -o "${f%.*}".plot -m 1000 -q 2000" ;done >plot.sh
```



### Assess duplication through dotplots

* Artiodactyla (even-toed ungulates and whales)
  * Ruminantia 
    * Tragulina -- missing
      * Tragulus kanchil chromosomal
        * wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/376/925/GCA_022376925.1_ASM2237692v1/GCA_022376925.1_ASM2237692v1_genomic.fna.gz
          * Genomic region mostly present
    * Pecora -- present
      * Bison bison
      * Cervus canadensis
        * Highly identical
      * Bos taurus
        * Highly identical
      * bubalis bubalis (water buffalo)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/019/923/935/GCF_019923935.1_NDDB_SH_1/GCF_019923935.1_NDDB_SH_1_genomic.fna.gz
          * almost perfect


      * Ovis aries (sheep)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/772/045/GCF_016772045.2_ARS-UI_Ramb_v3.0/GCF_016772045.2_ARS-UI_Ramb_v3.0_genomic.fna.gz
          * Highly identical
      * Capra hircus (goat)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/041/735/815/GCA_041735815.1_T2T-goat2.0/GCA_041735815.1_T2T-goat2.0_genomic.fna.gz
          * Highly identical
      * Muntiacus reevesi (reeves muntjac)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/963/930/625/GCF_963930625.1_mMunRee1.1/GCF_963930625.1_mMunRee1.1_genomic.fna.gz
          * Appears completely absent
  * Suina
    * Suidae(pig) -- present
      * Phacochoerus africanus (common warthog)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/906/955/GCF_016906955.1_ROS_Pafr_v1/GCF_016906955.1_ROS_Pafr_v1_genomic.fna.gz
          * Mostly degraded but appears present maybe those are genes in synteny
      * Sus scrofa  (pig)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/006/511/355/GCA_006511355.2_NSME_pig_1.2/GCA_006511355.2_NSME_pig_1.2_genomic.fna.gz
          * Genomic region degraded if even present at all.
    * Tayassuidae (peccaries) -- no matches
      * Catagonus wagneri (Chacoan peccary)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/004/024/745/GCA_004024745.2_CatWag_v2_BIUU_UCD/GCA_004024745.2_CatWag_v2_BIUU_UCD_genomic.fna.gz
          * Most missing.
  * Tylopoda
    * Camelus dromedarius present with extra inversion/transposition
      * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/036/321/535/GCF_036321535.1_mCamDro1.pat/GCF_036321535.1_mCamDro1.pat_genomic.fna.gz
          * Looks to be mostly there, but some weird stuff going on in the other strand
  * Whippormorpha
    * Hippopotamus amphibius kiboko 
      * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/030/028/045/GCF_030028045.1_mHipAmp2.hap2/GCF_030028045.1_mHipAmp2.hap2_genomic.fna.gz
        * Highly conserved
    * Cetacea (whales) -- present
      * Tursiops truncatus (common bottlenose dolphin)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/011/762/595/GCF_011762595.1_mTurTru1.mat.Y/GCF_011762595.1_mTurTru1.mat.Y_genomic.fna.gz
          * Mostly conserved
      * Eschrichtius robustus (grey whale)
        * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/028/021/215/GCF_028021215.1_mEscRob2.pri/GCF_028021215.1_mEscRob2.pri_genomic.fna.gz
          * Highly identical
  * Equus asinus/ denzhou donkey
    * https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/077/325/GCF_016077325.2_ASM1607732v2/GCF_016077325.2_ASM1607732v2_genomic.fna.gz
      * Seems highly degraded but maybe 30% present (genes?)

##### Protein sequences of genes within Bison's duplication 
```
>Bisbis_mRNA5156 NOA full copy
MTALWNSWPVPAVLRSSGATVRVRKGGSALLPTPAFLMLPARLARRLLCGFLRGPTPIVTRNGVRETLLERRCATDYSSRHSAGLGRGLPRGATATGGNPGGADLEESFLFPEYVLDSESEATLQDQLRELQQRQEEEERRIEQQREERRQQKLGAGRRVHQVVGHPDPTVPPSGQNCSGCGAELHCQDPGVPGYLPSEKFNSAVAEEGGLERTVCQRCWLLVHHRRALRLQVSQGQFLELVSAALRRPEPALVLYMVDLLDLPDTLLPHLPALVGPKQLIVLGNKVDLLPQDTLNYRQRLRERLWDECIGAGLLPPRGYRRAQRSSGDRPRGGEDNANLPSKSSTVLRDVRLISAKTGYGVEELISALQRSWRYRGDVYLVGSTNAGKSTLFNTLLESDYCIAKGAEAIDRATISPWPGTTLNLLKFPICNPTPYRMFQRQKRLKRDATEAEEDLSQQEQNKLNLLKKHGYLVGRVGRTFSYSEAQKDKAAFEFDADSFAFDMGNEPVLAADKSTKRVELTPEDVKDAHWFYDTPGITKENCILSLLTEKEVNIVLPTHSIIPRTFMLKPGMVLFLGALGRIDFLKGNQSAWFTVVASNFLPVHITSLDKADTMYQKHAGHTLLKVPVGGEERMAGFPPLVAEDITLDEGLGESEAVADIKFSSAGWVAVTPQFKDTLTLRGYTPQGTVLTVRRPLLPHIVNIKGKRIKGSVAYKTKRPPALMYNLQKKR*
>Bisbis_mRNA5157 rest
MGMALPNDMYDLPDLSRAELAAPQLIMLANVALTGEVNGGCCDYLVGEERQMAELMPVGDSNFSDSDGEGLEESPEVKGEPSGLENMELESLELNVVQPRPVFEVAAASETYSSNKDVPQETPVAEDKCKNLKTKPFRCKPCQYEAESEEQFVHHIRVHSAKKFFVEESAEKQAKARESGSSTGEEGDFSKGPIRCDRCGYNTNRYDHYTAHLKHHTRAGDNERVYKCIICTYTTTEKNNYVQHVRTHTGERPYKCELCPYSSSQKTHLTRHMRTHSGEKPFKCDQCSYVASNQHEVTRHARQVHNGPKPLNCPHCDYKTADRTSKKCNLQYHFKSKHPTCPNKTMDVSKVKLKKTKKREADLPDNKLTSEKPETEQTKGKGGCDWEEKMRGL*
>Bisbis_mRNA5158 noa
MSDCGMAIGAGLLPPRGYRRPQHLSGHRPPDGEENENVQSKIRTVLRAVRLISAKTGYGVEELISALQRSWRYRGDVYLVGATYAGKPVSLVYSCGFQLSSCFVGKGGYYISEEAHGLYATEGNFTPSTFQKGNNVAFLMFWASLVAQTVKKLPSVWETWVHPWFRKIPWRRNYQPTPVFLPGESHGQRSLVGYSLHGLKELDTTERLTHTH*
>Bisbis_mRNA5159 rest full copy
MKDIYLSVKERRRGPSPLLAQKGRAQIMATQVMGQSSGGGGLFTGSGTMGMALPNDMYDLPDLSRAELAAPQLIMLANVALTGEVNGSCCDYLVGEERQMAELMPVGDSNFSDSDGEGLEESPEVKGEPSGLENMELESLELNVVQPRPVFEVAAASETYSSNKDVPQETPVAEDKCKNLKTKPFRCKPCQYEAESEEQFVHHIRVHSAKKFFVEESAEKQAKARESGSSTGEEGDFSKGPIRCDRCGYNTNRYDHYTAHLKHHTRAGDNERVYKCIICTYTTVSEYHWRKHLRNHFPRKVYTCGKCNYFSDRKNNYVQHVRTHTGERPYKCELCPYSSSQKTHLTRHMRTHSGEKPFKCDQCSYVASNQHEVTRHARQVHNGPKPLNCPHCDYKTADRSNFKKHVELHVNPRQFNCPVCDYAASKKCNLQYHFKSKHPTCPNKTMDVSKVKLKKTKKREADLPDNKLTSEKPETEQTKGKGDVTGKKNERSVKAEKKDNVSKEKKPCSNASSQVTTRTRKSAMEGQEVDASPGNCSEKSCKSKKSKRKVEAEARPLQEPVNDEEPVTKKKRKAESKSKNSQEVPKGDSKVEENKKQNICVKNSTKKKTVRSKSCKKSIQPAQRRPTQMESAQVGCVQTEPLPPPSPPPPPPVGCGEVEVVQKGPVPMEPSPPMEPSPPMEPVEVTPVEMEPSPPLPPPPPEPAQVGSVQVEPPPPPPPLVGDAEIEVVQKGPVETEPPPPMEPIPRRSPRKDNRKEKSSMLSEMARKEQVLIEVGLVPVKDKQLLKESASAQDLFPPSPPLPKESLKGEESKDQNLFPAGEGNEEAPLQKVEAEEAGKSLAGVAAVIKESANTSSSEENLNMPEGETSEDKHQAEAMLCEMEMDTDEKKAENFPSRDSAVEEPVSPPLPALPLEKHEAVSTTAVASPPVTVAVNESQEMDEDEGIHSHDGSDLSDNTSEDSDDSGLNGARPVPQETSGKDGKDALAVKVAEGDFVCIFCDRSFRKEKDYSKHLNRHLVNVYFLEKAAQGQE*
```
### Identify chromosomes that have these genes and extract the intervening intergenic region with genes. 
```
for f in *fa *fna *fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../DuplicatedProteins.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic "$f"  -protein DuplicatedProteins.fasta -gff3out -o "${f%.*}".aln -force -skipalignmentout";done  >gth.sh
```

##### Manual inspection of Genomethreader alignments following the order of NCBI Taxonomy
Looking back on this now it seems I was counting the number of genes on each chromosmoe that were in each genome based on genomethreader alignments of all four of my bison genes. Two of these genes were fragmented versions of the other two, so there was some cross alignment.  
* CleanGCF_016077325.2_ASM1607732v2_genomic.aln   2 -- 5159 and 5157 are the same gene; 5159/5157,5156
* GCA_022376925.1_ASM2237692v1_genomic.aln        3 -- 5157 and 5159 are the same gene, 5158 and 5159 are the same gene; 5158,5159/5157,5158/5156
* CleanGCF_011762595.1_mTurTru1.mat.Y_genomic.aln 3 -- 5157 and 5159 are the same gene and are duplicated on to another chromosome; 5159/5157, 5156 and then 5159/5157 as the same gene on another chromosome
* CleanGCF_028021215.1_mEscRob2.pri_genomic.aln   2 --  5159 and 5157 are the same gene; 5156,5159/5157
* GCF_036321535.1_mCamDro1.pat_genomic.aln        3 -- 5159/5157, 5156, 5159/5157 -- 14mb apart between the last two genes
* CleanGCA_004024745.2_CatWag_v2_BIUU_UCD_genomic.aln     1 -- Bisbis_mRNA5157  -- only one 40kb region
* CleanGCF_030028045.1_mHipAmp2.hap2_genomic.aln  2 -- 5159/5157, 5156
* GCA_006511355.2_NSME_pig_1.2_genomic.aln        2  5157,5156
* GCF_016906955.1_ROS_Pafr_v1_genomic.aln 2 -- 5157,5156
* GCF_963930625.1_mMunRee1.1_genomic.aln  3 -- 5156,5159/5157,5158
* CervusCanadensisGenomeSoftmasked.aln    3 -- 5157 and 5159 are the same gene; 5158,5159/5157,5156
* FinalBisonGenome.aln    4
* CattleGenome.aln        3 5157 and 5159 are the same gene here; 5158,5159/5157,5156
* GCA_041735815.1_T2T-goat2.0_genomic.aln 4 -- 5157 and 5159 are the same gene; 
* GCF_016772045.2_ARS-UI_Ramb_v3.0_genomic.aln    4 -- 5159 and 5157 are the same gene; 5157,5158,5159/5157, 5156
* CleanGCF_019923935.1_NDDB_SH_1_genomic.aln      3 -- 5159 and 5157 are the same gene; 5156,5159/5157,5158


##### NCBI Taxonomy Species Phylogeny
![NCBI Taxonomy Species Phylogeny](./Assets/DuplicationPhylogeny.png)




### Minimap Sequential to get synteny plots
```


echo "sh runMinimap.sh EquusAsinusChromosome3NC_052179.fasta TragulusKanchilUnknownJAIOJX010000025.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh TragulusKanchilUnknownJAIOJX010000025.fasta TursiopsTruncatusChromosonme4and11.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh TursiopsTruncatusChromosonme4and11.fasta EschrichtiusRobustusChromosome4NC_090827.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh EschrichtiusRobustusChromosome4NC_090827.fasta CamelusDromedariusChromosome1NC_087436.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh CamelusDromedariusChromosome1NC_087436.fasta CatagonusWagneriUnknownPVHT020000886.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh CatagonusWagneriUnknownPVHT020000886.fasta HippopotamusAmphibiusChromosome3NC_080188.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh HippopotamusAmphibiusChromosome3NC_080188.fasta SusScrofaChromosome8CP071559.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh SusScrofaChromosome8CP071559.fasta PhacochoerusAfricanusChromosome10NC_062553.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh PhacochoerusAfricanusChromosome10NC_062553.fasta MuntiacusReevesiChromosome22NC_089270.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh MuntiacusReevesiChromosome22NC_089270.fasta CervusCanadensisChromosome_06.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh CervusCanadensisChromosome_06.fasta BisonChromChromosome_06_pilon.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh BisonChromChromosome_06_pilon.fasta BosTaurusChromosome6NC_037333.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh BosTaurusChromosome6NC_037333.fasta CapraHircusChromosome6CP168616.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh  CapraHircusChromosome6CP168616.fasta OvisAriesChromosome6NC_056059.fasta" >>MinimapChromosomes.sh
echo "sh runMinimap.sh  OvisAriesChromosome6NC_056059.fasta BubalisBubalisChromosome7NC_059163.fasta" >>MinimapChromosomes.sh
```



## Following the same order as the phylogeny to ensure the synteny is really there. 

##### Anything to NC_052179 Equus asinus

The gene in E. asinus has about 30% of the size of the cluster in others, so a 75kb region makes sense here.  

```
 less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="NC_052179.1" && $1=="JAIOJX010000025.1" && $3>139103051 && $4<139451988 && $6!=$1' >TkanchilRegiontoEasinusRegion.paf
 less TkanchilRegiontoEasinusRegion.paf |awk -F"\t" 'BEGIN {OFS="\t"} {print $6,$7,$8,$9,$5,$1,$2,$3,$4,$10,$11,$12,$13,$14,$15,$16}' >FixedTkanchilRegiontoEasinusRegion.paf
 
 less TkanchilRegiontoEasinusRegion.paf |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>3000 {print $0,$3-$2}' |less


NC_052179.1     141647278       141660990 13712
NC_052179.1     141686553       141772659 86106
```


##### Tursiops Truncatus Chromosome 1 (NC_047038.1) and chromosome 4 (NC_047044.1) to JAIOJX010000025.1 Tragulus kanchil (lesser mouse deer) chromsome unknown  

This did not come out well using T. truncatus, so used bison. 
```
 less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="JAIOJX010000025.1" && $1=="NC_090827.1" && $3>75487945 && $4<75794582 && $6!=$1' >TtruncatusRegiontoTkanchilRegion.paf

 less TtruncatusRegiontoTkanchilRegion.paf  |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>3000 {print $0,$3-$2}' |less


JAIOJX010000025.1       139070784       139079466 8682
JAIOJX010000025.1       139113051       139441988 328937
```



##### Eschrichtius robustus chromosome 4 to Tursiops Truncatus (bottlenose dolphin) Chromosome 1 (NC_047038.1) and chromosome 4 (NC_047044.1) the chromosome 4 minimap is missing. 
```
less TursiopsTruncatusChromosonme4and11_EschrichtiusRobustusChromosome4NC_090827_minimap2.paf |awk '$1=="NC_047038.1" && $6=="NC_090827.1" && $8>75477460  && $9<75894843 && $6!=$1' >ErobustusRegiontoTtruncatusRegion.paf
less ErobustusRegiontoTtruncatusRegion.paf |awk -F"\t" 'BEGIN {OFS="\t"} {print $6,$7,$8,$9,$5,$1,$2,$3,$4,$10,$11,$12,$13,$14,$15,$16}' >FixedErobustusRegiontoTtruncatusRegion.paf  

less ErobustusRegiontoTtruncatusRegion.paf  |awk '($4-$3)>100 {print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 50000 -i - |awk ' ($3-$2)>3000 {print $0,$3-$2}' |less

NC_090827.1     75497945        75784582 286637
```


#####  NC_087436.1 Camelus dromedarius chromosome 1 to NC_090827.1 aka Eschrichtius robustus chromosome 4
Since camel had two regions and the current phylogeny has them equidistant, I decided to use Catagonus as query again here, not camel as stated above. This hit was the only output
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="NC_090827.1" && $1=="NC_087436.1" && $3>60839650  && $4<60971803 && $6!=$1' >CdromendariusRegiontoErobustusRegion.paf      
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="NC_090827.1" && $1=="NC_087436.1" && $3>84027960  && $4<84215884 && $6!=$1' >>CdromendariusRegiontoErobustusRegion.paf      
less CdromendariusRegiontoErobustusRegion.paf |awk -F"\t" 'BEGIN {OFS="\t"} {print $6,$7,$8,$9,$5,$1,$2,$3,$4,$10,$11,$12,$13,$14,$15,$16}' >FixedCdromendariusRegiontoErobustusRegion.paf  
less CdromendariusRegiontoErobustusRegion.paf |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 50000 -i - |awk ' ($3-$2)>3000 {print $0,$3-$2}' |less

NC_090827.1     75477460        75894843 417383
```

##### Catagonus wagneri PVHT020000886.1 to NC_087436.1 Camelus dromedarius chromosome 1
Only four hits came out of this, next largest was 17.5kb.  very clear delination of synteny
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="NC_087436.1" && $6=="PVHT020000886.1" && $8>30351561  && $9<30519014 && $6!=$1' >CwagneriRegiontoCdromendariusRegion.paf      
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="NC_087436.1" && $6=="PVHT020000886.1" && $8>7190006  && $9<7231708 && $6!=$1' >>CwagneriRegiontoCdromendariusRegion.paf      
 
less FixedCwagneriRegiontoCdromendariusRegion.paf  |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 50000 -i - |awk ' ($3-$2)>3000 {print $0,$3-$2}' |less

NC_087436.1     60849650        60961803 112153
NC_087436.1     84037960        84205884 167924
```


##### Hippopotamus amphibius chromosome 3 to Catagonus wagneri unknown chromosome PVHT020000886.1 

There were not lots of hits using the pipeline below, so had to change params until I could get a reasonably sized hit
```
 less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="PVHT020000886.1" && $6=="NC_080188.1" && $8>31240758  && $9<31587474 && $6!=$1' >HamphibiusRegiontoCwagneriRegion.paf                                                                                
 
less HamphibiusRegiontoCwagneriRegion.paf  |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 50000 -i - |awk ' ($3-$2)>3000 {print $0,$3-$2}' |less

PVHT020000886.1 7190406 7231308 40902
PVHT020000886.1 30361561        30509014 147453
```


##### Sus scrofa chromosome 8 to NC_080188.1 Hippopotamus amphibius chromosome 3
This should be quite a difference based on phylogeny, but is a very nice ~300kb region
```
 less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="NC_080188.1" && $6=="CP071559.1" && $8>56702070  && $9<56990777 && $6!=$1' >SscrofaRegiontoHamphibiusRegion.paf                                                                                
 
less SscrofaRegiontoHamphibiusRegion.paf  |awk '($4-$3)>500 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 10000 -i - |awk ' ($3-$2)>10000 {print $0,$3-$2}' |less

NC_080188.1     31240758        31257668 16910
NC_080188.1     31311548        31329645 18097
NC_080188.1     31369013        31381279 12266
NC_080188.1     31464984        31478440 13456
NC_080188.1     31514905        31539187 24282
NC_080188.1     31575843        31587474 11631
```

##### NC_062553.1 Phacochoerus africanus chromosome 10 to CP071559.1 Sus scrofa chromosome 8

There were lots of other hits here that also looke dlarge using the same params as the others.   Only one 288kb fragment stood out after modifying params, next highest was 21.2kb.
```
 less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="CP071559.1" && $6=="NC_062553.1" && $8>55756028  && $9<56037029 && $6!=$1' >PafricanusRegiontoSscrofaRegion.paf                                                                                
 
less PafricanusRegiontoSscrofaRegion.paf  |awk '($4-$3)>500 {print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 10000 -i - |awk ' ($3-$2)>10000 {print $0,$3-$2}' |less


 CP071559.1      56702070        56990777 288707
```


##### Muntiacus reevesi chromosome 2 to NC_062553.1 Phacochoerus africanus chromosome 10
```
 less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="NC_062553.1" && $6=="NC_089270.1" && $8>42074001 && $9<42355230 && $6!=$1' >MreevesiRegiontoPafricanusRegion.paf                                                                                
 
 less MreevesiRegiontoPafricanusRegion.paf  |awk '($4-$3)>100 {print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_062553.1     55756028        55772857 16829
NC_062553.1     55798785        55845621 46836
NC_062553.1     55866762        55890077 23315
NC_062553.1     55974367        56037029 62662
```

##### Cervus canadensis chromosome_06 to NC_089270.1 aka Muntiacus reevesi chromosome 2
There were lots of other small hits, but a few larger ones are nearby and up to 20.8kb that are 300 kb away from the largest hit below at 281kb
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="NC_089270.1" && $1=="Chromosome_06" && $3>5337048 && $4<5580154 && $6!=$1' >CcanadensisRegionMreevesiRegion.paf                                                                                     

less CcanadensisRegionMreevesiRegion.paf |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_089270.1     42074001        42355230 281229
```

##### Bison to Chromosome_06 of Cervus canadensis

Nothing else nearby, 21kb was second largest window and far away.
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="Chromosome_06" && $6=="Chromosome_06_pilon" && $8>45396000 && $9<45604001 && $6!=$1' >BisonRegionCcanadensisRegion.paf

less BisonRegionCcanadensisRegion.paf |awk '($4-$3)>100 {print $1,$3,$4}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less
contig  start end length

Chromosome_06   5337048 5580154 243106
```

##### Bison to NC_037333.1 aka Bos taurus chromosome 6
There was so much homology here that the same parameters used above did not work.  Initial alignment had to be 100bp, merge would only provide so much resolution at 100kb, so down to 20kb here, and then a 5kb cutoff at the final merged alignment size as there were numerous homologous hits just under 5kb.  These could be TE's, genomic repeats, or paralogous genes, with the later being the least likely. 
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="NC_037333.1" && $1=="Chromosome_06_pilon" && $3>45396000 && $4<45604001 && $6!=$1' >BisonRegiontoBtaurusRegion.paf

less BisonRegiontoBtaurusRegion.paf |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less


contig  start end length
NC_037333.1     72135856        72237704 101848
NC_037333.1     72268367        72386158 117791
```


##### Bos taurus to Capra hircus is missing from the file, but can be found in reverse.  odd?  so here are the coorinates that correspond to the above coordinates in cattle.
```
#NC_037333.1 aka Bos taurus chromosome 6 to Capra hircus chromosome 6 (CP168616.1), note the query is subject and subject query.
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$6=="NC_037333.1" && $1=="CP168616.1" && $8>72130856 && $9<72365801 && $6!=$1' >ChircusRegion_BtaurusRegion.paf


less ChircusRegion_BtaurusRegion.paf |awk '($4-$3)>100 {print $1,$3,$4}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less


CP168616.1      80516524        80738996 222472

Very clear cutoff here. 
```

##### Capra hircus to Ovis aries also needs to be in reverse

There was lots of homology here, some 10-20kb regions, but nothing near 75 and 95kb. 
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk ' $1=="CP168616.1" && $3>80516524 && $4<80738996 && $6!=$1' >ChircusRegion_OariesRegion.paf

less ChircusRegion_OariesRegion.paf |awk '$6=="NC_056059.1" && ($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>50000 {print $0,$3-$2}' |less

NC_056059.1     72869617        72965296 95679
NC_056059.1     73051471        73127070 75599
```

##### NC_056059.1 Ovis aries to Bubalis bubalis
```
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk ' $1=="NC_056059.1" && $3>72869617 && $4<73127070 && $6!=$1' >OariesRegion_BbubalisRegion.paf
less OariesRegion_BbubalisRegion.paf |awk '$6=="NC_059163.1"' |awk '($4-$3)>100 {print $6,$8,$9}' |tr " " "\t" |sort -k1,1V -k2,3n |bedtools merge -d 20000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_059163.1     44989048        45239535 250487
```


#  Restarting synteny using Jbrowse 2 to see gene variation as well. 

I need sequential synteny for each species along the tree to demonstrate the changes in this duplication. It would not hurt to filter out the very small alignments in paf file for some comparisons.
I have renamed the genes from the genomethreader alignments to represent the mRNAs they most likely represent using Note= on the gene entries in the gff. It might be interesting to have the native genes present for better comparisons via RNAseq alignments.  Other tracks that might be useful could be repeats, as this is a duplication.   I have prepared EDTA for for Bison, but only LTRs a few hundred kb away (no repeats obviously found in duplication). 

##### BUSCO Species Phylogeny 
![BUSCO Species Phylogeny](./Assets/SharuPhylogeny.png)


##### Remap in the correct phylogenetic order
```
#ran on laptop due to hpc outage
~/Documents/3Steve_Olsen/Bison/15_Duplication/Genomes

echo "sh runMinimap.sh TragulusKanchilUnknownJAIOJX010000025.fasta MuntiacusReevesiChromosome22NC_089270.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh MuntiacusReevesiChromosome22NC_089270.fasta CervusCanadensisChromosome_06.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh CervusCanadensisChromosome_06.fasta CapraHircusChromosome6CP168616.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh CapraHircusChromosome6CP168616.fasta OvisAriesChromosome6NC_056059.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh OvisAriesChromosome6NC_056059.fasta BubalisBubalisChromosome7NC_059163.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh BubalisBubalisChromosome7NC_059163.fasta BisonChromChromosome_06_pilon.fasta"  >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh BisonChromChromosome_06_pilon.fasta BosTaurusChromosome6NC_037333.fasta"  >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh BosTaurusChromosome6NC_037333.fasta HippopotamusAmphibiusChromosome3NC_080188.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh HippopotamusAmphibiusChromosome3NC_080188.fasta EschrichtiusRobustusChromosome4NC_090827.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh EschrichtiusRobustusChromosome4NC_090827.fasta TursiopsTruncatusChromosonme4and11.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh TursiopsTruncatusChromosonme4and11.fasta EquusAsinusChromosome3NC_052179.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh EquusAsinusChromosome3NC_052179.fasta CamelusDromedariusChromosome1NC_087436.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh CamelusDromedariusChromosome1NC_087436.fasta CatagonusWagneriUnknownPVHT020000886.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh CatagonusWagneriUnknownPVHT020000886.fasta PhacochoerusAfricanusChromosome10NC_062553.fasta" >>MinimapChromosomesRetree.sh
echo "sh runMinimap.sh PhacochoerusAfricanusChromosome10NC_062553.fasta SusScrofaChromosome8CP071559.fasta" >>MinimapChromosomesRetree.sh
```

These were successful in producing synteny paf files in the order of the species in the busco tree.  Synteny was supplemented with genomethreader mapping of the four proteins listed in the top of this repo. 


**MSA analysis of NOA1 fragment mRNA5158**
I extracted the genomethreader alignment proteins from JBROWSE2, though Bison was kept as the original annotation.   I installed mafft on my laptop and produced protein alignments. The fragment and the whole protein are so much different in length that they cannot truly be aligned well and gain any insight into the evolution. 
```
The first 50 amino acids of NOA fragment 5158 seem to be variable across species that have it, with Bison, Elk, and Cattle clustering similarly with near exact N termini.  Sheep and goat copies just truncated the first 34 amino acids off of the protein that is in these other three. Bison's protein retains the G5 and G1 box of YqeH or YlqF_related GTPase Family All of these fragments, except for maybe M. reevesi have the YqeH domain, also known as YlqF_related_gtpas_superfamily. 
"Circularly permuted YqeH GTPase; YqeH is an essential GTP-binding protein. Depletion of YqeH induces an excess initiation of DNA replication, suggesting that it negatively controls initiation of chromosome replication. The YqeH subfamily is common in eukaryotes and sporadically present in bacteria with probable acquisition by plants from chloroplasts. Proteins of the YqeH family contain all sequence motifs typical of the vast class of P-loop-containing GTPases, but show a circular permutation, with a G4-G1-G3 pattern of motifs as opposed to the regular G1-G3-G4 pattern seen in most GTPases."

#Created maximum liklihood tree (ProML)using mafft alignments in bioedit using Jones-Taylor-Thornton model of aa change.
((Mreevesi_Frag_mRNA5158:7.91850,Ccanadensis_Frag_mRNA5158:4.18675):11.77511,
(Bbubalis_Frag_mRNA5158:43.10458,((Oaries_Frag_mRNA5158:6.76396,Chircus_Frag_mRNA5158:5.20306):30.62972,
(Btaurus_Frag_mRNA5158:3.72875,Bbison_Frag_mRNA5158:2.19210):7.22295):3.11338):0.00010,
Tkanchil_Frag_mRNA5158:34.92464);


This phylogeny is a bit weird, as there are not any good snps to cluster half of the species that have this fragment. 
```

**MSA analysis of NOA1 Full length copy mRNA5156**
```
These proteins were very similar, but 8 of these species have a truncation of the N terminus and most do not start with Methionine. The C terminus is highly conserved. BLAST conserved domains search revealed this protein is the YqeH GTPase. This protein has a tp-Mg2+ binding site near a G4 box, then G5/G1 box, then G1 box, then G2 box and the switch region.   

#Created maximum liklihood tree using mafft alignment in Bioedit
(((((((Oaries_Full_mRNA5156:0.96481,Chircus_Full_mRNA5156:1.44974):2.63591,
(Bbubalis_Full_mRNA5156:1.44629,(Btaurus_Full_mRNA5156:0.48117,Bbison_Full_mRNA5156:0.24037):1.93239):0.99409):2.88035,
(Ccanadensis_Full_mRNA5156:0.97119,Mreevesi_Full_mRNA5156:2.88850):3.26282):6.42868,
Tkanchil_Full_mRNA5156:14.59497):6.77266,(Hamphibicus_Full_mRNA5156:8.99026,
(Erobustus_Full_mRNA5156:3.61120,Ttruncatus_Full_mRNA5156:3.28308):4.06920):1.33237):4.93592,
Cdromendarius_Full_mRNA5156:13.39951):2.03179,(Pafricanus_Full_mRNA5156:1.79080,
Sscrofa_Full_mRNA5156:0.31981):16.04458,Easinus_Full_mRNA5156:12.82854);

This phylogeny is very close to the expected phylogeny generated with NCBI Taxonomy above.  
```

**MSA analysis of RE1 Full length copy mRNA5159**
```
These proteins were even more similar than the full length NOA1 proteins. From Bison 117-461aa the MSA sequences were almost exact between species. At bison 622aa the related species begin to diverge via insertions of 2-8aa sequences (6-24nt) allowin 11 large gaps in the alignment. Within this region of gaps, we found a protein domain in E. asinus's protein to Formin-homology repeats (pfam06346) of ~12 residues. At 734AA this protein becomes more highly conserved across species. In bison this region is lacking domains, but all species likely have COG5048 which contains two zinc finger double domains and one C2H2zinc finger domain, along with zinc and nucleic acid binding sites. 

#Created maximum liklihood tree using mafft alignment in Bioedit
(((((((Oaries_Full_mRNA5159_t1:1.40276,Chircus_Full_mRNA5159_t1:1.39459):4.11994,
(Bbubalis_Full_mRNA5159_t1:2.13675,(Btaurus_Full_mRNA5159_t1:0.73921,Bbison_Full_mRNA5159_t1:2.20653):1.77804):2.02713):1.90600,
(Ccanadensis_Full_mRNA5159_t1:2.18422,Mreevesi_Full_mRNA5159_t1:3.38434):8.01562):6.37318,
Tkanchil_RE1_Full_mRNA5159_t1:22.39824):5.07940,(Erobustus_Full_mRNA5159_t1:3.31078,
(Ttruncatus_Full_mRNA5159_Orig_t1:2.37231,Ttruncatus_Full_mRNA5159_Duplication_t1:9.94073):2.33938):5.25642):3.02364,
Hamphibius_Full_mRNA5159_t1:11.08176):5.52206,(Cdromendarius_Full_mRNA5159_Duplication_t1:4.67344,
Cdromendarius_Full_mRNA5159_Orig_t1:6.56606):9.93241,Easinus_RE1_Full_mRNA5159_t1:14.92148);
```

**MSA analysis of RE1 Frag length copy mRNA5157**
```
This protein seems to be very very highly conserved from the first amino acid to bisons 236aa.  Notable divergence in the C terminal sequence occurs in two clusters. Cdromendarius_Duplication_t2, Bbison_t1, Cwagneri_t1, Tkanchil_t2, Ccanadensis_t2, and Mreevesi_t2 all have much longer divergent sequences after 236aa that are highly similar within clades. Blasting representative sequences from each clade revealed that the proteins with longer tails retained a cog5048 superfamily domain with one zinc finger double barrel domain, one C2H2 type zinc finger domain, a nucleic acid binding site, and multiple Zn binding sites. While these sequences were highly conserved, the lack of a domain clouds their involvement in the biology of the cell, though genes stay conserved for a reason.


#Created maximum liklihood tree using mafft alignment in Bioedit

(Cdromendarius_Frag_mRNA5157_Orig_t2:6.53769,((((Cdromendarius_Frag_mRNA5157_Duplication_t2:6.93729,(Bbison_Frag_mRNA5157_t1:7.22123,
((Cwagneri_Frag_mRNA5157_t1:21.97822,Tkanchil_RE1_Frag_mRNA5157_t2:9.63965):4.20660,
(Ccanadensis_Frag_mRNA5157_t2:0.43764,Mreevesi_Frag_mRNA5157_t2:0.87125):2.14187):0.74259):0.00010):18.62980,
(((Chircus_Frag_mRNA5157_t1:1.28698,(Oaries_Frag_mRNA5157_t1:0.00010,(Oaries_Frag_mRNA5157_t2:0.00010,
Chircus_Frag_mRNA5157_t2:1.92239):2.57322):1.28422):1.93183,
Bbubalis_Frag_mRNA5157_t2:0.64026):0.64086,Btaurus_Frag_mRNA5157_t2:0.00010):1.58062):1.23000,
(Hamphibius_Frag_mRNA5157_t2:5.21262,((Ttruncatus_Frag_mRNA5157_Orig_t2:0.00010,Ttruncatus_Frag_mRNA5157_Duplication_t2:19.02955):1.28869,
Erobustus_Frag_mRNA5157_t2:0.00000):0.00000):2.44179):3.10364,
(Pafricanus_Frag_mRNA5157_t1:0.64567,Sscrofa_Frag_mRNA5157_t1:0.00010):27.31489):1.72191,
Easinus_RE1_Frag_mRNA5157_t2:6.42313);

```


### Create Jbrowse tracks of the tandem duplication 
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment


#approximate locations with duplication homology.  self blast and cross blast if multiple locations
JAIOJX010000025.1:138000000-140000000
NC_089270.1:41000000-43000000
Chromosome_06:5000000-7000000
CP168616.1:79000000-81000000
NC_056059.1:72000000-74000000
NC_059163.1:44000000-46000000
Chromosome_06_pilon:45000000-46000000
NC_037333.1:71000000-73000000
NC_080188.1:30000000-32000000
NC_090827.1:75000000-77000000
NC_047038.1:75000000-77000000
NC_052179.1:141000000-143000000
NC_087436.1:60000000-62000000
NC_087436.1:83000000-85000000
PVHT020000886.1:6000000-8000000
PVHT020000886.1:29000000-31000000
NC_062553.1:55000000-56000000
CP071559.1:56000000-58000000



cat ../*Chromosome*fasta ../*Unknown*fasta >AllSingleChromosomes.fasta
samtools faidx AllSingleChromosomes.fasta

less Regions.tab|while read line; do echo "samtools faidx AllSingleChromosomes.fasta "$line" >"${line%-*}".fasta";done |sed 's/://2' >extractRegions.sh
```
**Using BLAST**
```
for f in  *000.fasta;do echo "blastn -task megablast -word_size 28 -max_target_seqs 10 -query "$f" -db "$f" -outfmt 6 -num_threads 36 -out "${f%.*}"_"${f%.*}".blastout"; done >blasts.sh

I tried extracting the positions from a -outfmt 6 self blast, but getting the syntenic regions was much harder than I had thought, with trying to merge regions. 
```

**Using Satsuma2**
```
for f in *000.fasta; do echo "ml satsuma2; export SATSUMA2_PATH=/opt/rit/el9/20230413/app/linux-rhel9-x86_64_v3/gcc-11.2.1/satsuma2-2021-03-04-dxdbh5nu7hvdfptrcizjgldfb3mrthgv/bin ; SatsumaSynteny2 -t "$f" -q "$f" -o satsuma"${f%.*}".output" ;done  >satsuma2s.sh 

This program run was a failure as it seemed to lose path after running for some time. 
```

**Manual online NCBI BLAST dotplot duplication refinement**
I ended up using sections of the genome that were at ~500kb away from the duplicated genes proposed ancestral site.   These sections were queried online with NCBI BLASTns to self to identify the secondary alignment in dotplots. Initially these ~1mb sections of the genome were queried, and then positions of duplications were identified manually and then mathematically added to the beginning of the section of the genome that was snipped. These positions were converted to bed format and displayed in JBrowse. 


### Some of these duplications are not just RE-1 and NOA1, get and format native annotations for each species.
Take coordinates from my notebook and place in respective bed files. 
```
vi Bison.bed
vi Tkanchil.bed
vi Mreevesi.bed
vi Ccanadensis.bed
vi Chircus.bed
vi Oaries.bed
vi Bbubalis.bed
vi Btaurus.bed
vi Hamphibius.bed
vi Erobustus.bed
vi Ttruncatus.bed
vi Cdromendarius.bed
vi Pafricanus.bed
vi Sscrofa.bed
```
Format the files for display
```
Documents/3Steve_Olsen/Bison/15_Duplication/01_Duplications4JB/

for f in *bed; do sort -k1,1 -k2,3 $f >SortedDuplicate$f;done
for f in SortedDuplicate*bed;do bgzip $f;done
for f in *gz; do tabix -f -p bed $f;done
```
These worked out nicely. 


### Need native annotations from each assembly, as it appears the duplication is larger in other species. 

M. reevesi
```
sort -k1,1V -k4,5V GCF_963930625.1_mMunRee1.1_genomic.gff |awk '$1=="NC_089270.1"' > NC_089270.1.gff
bgzip NC_089270.1.gff
tabix -p gff NC_089270.1.gff.gz
```

C. hircus
```
I grabbed the wrong assembly and cannot find the annotation for the cashmere goat. Need to find annotation or swap. 
```

O. aries
```
sort -k1,1V -k4,5V GCF_016772045.2_ARS-UI_Ramb_v3.0_genomic.gff |awk '$1=="NC_056059.1"' > NC_056059.1.gff
bgzip NC_056059.1.gff
tabix -p gff NC_056059.1.gff.gz
```

B. bubalis
```
awk '$1=="NC_059163.1"' GCF_019923935.1_NDDB_SH_1_genomic.gff |sort -k1,1V -k4,5V > NC_059163.1.gff
bgzip NC_059163.1.gff
tabix -p gff NC_059163.1.gff.gz


```

B taurus
```
awk '$1=="NC_037333.1"' GCF_002263795.3_ARS-UCD2.0_genomic.gff |sort -k1,1V -k4,5V > NC_037333.1.gff
gff3sort.pl NC_037333.1.gff >SortedNC_037333.1.gff
bgzip SortedNC_037333.1.gff
tabix -p gff SortedNC_037333.1.gff.gz
```
H. amphibius
```
awk '$1=="NC_080188.1"' GCF_030028045.1_mHipAmp2.hap2_genomic.gff >NC_080188.1.gff
gff3sort.pl NC_080188.1.gff >SortedNC_080188.1.gff
bgzip SortedNC_080188.1.gff
tabix -p gff SortedNC_080188.1.gff.gz
```
T. truncatus
```
awk '$1=="NC_047038.1"' GCF_011762595.1_mTurTru1.mat.Y_genomic.gff >NC_047038.1.gff
gff3sort.pl NC_047038.1.gff >Sorted47038.1.gff
bgzip NC_0Sorted47038.1.gff
tabix -p gff NC_0Sorted47038.1.gff.gz
```
E asinus -- this is a bubalis chromosome with another RE-1 copy. no duplication
```
awk '$1=="NC_052179.1"' GCF_041296235.1_EquAss-T2T_v2_genomic.gff >NC_052179.1.gff
gff3sort.pl NC_052179.1.gff >SortedNC_052179.1.gff
bgzip SortedNC_052179.1.gff
tabix -p gff SortedNC_052179.1.gff.gz
```

C. dromedarius
```
awk '$1=="NC_087436.1"' GCF_036321535.1_mCamDro1.pat_genomic.gff >NC_087436.1.gff
gff3sort.pl NC_087436.1.gff >SortedNC_087436.1.gff
bgzip SortedNC_087436.1.gff
tabix -p gff SortedNC_087436.1.gff.gz
```
C. wagneri
```
less Catagonus_wagneri.CatWag_v2_BIUU_UCD.113.gff3 |awk '$1=="PVHT020000886.1"' >PVHT020000886.1.gff3
gff3sort.pl PVHT020000886.1.gff3 >SortedPVHT020000886.1.gff3
bgzip SortedPVHT020000886.1.gff3
tabix -p gff SortedPVHT020000886.1.gff3.gz
```

P. africanus
```
awk '$1=="NC_062553.1"' GCF_016906955.1_ROS_Pafr_v1_genomic.gff >NC_062553.1.gff
gff3sort.pl NC_062553.1.gff >SortedNC_062553.1.gff
bgzip SortedNC_062553.1.gff
tabix -p gff SortedNC_062553.1.gff.gz
```
S. scrofa
```
This is not the reference yet and needs an annotation.  swap to the reference. 
```

To do when I return.  
* Map bos taurus annotation to T. kanchil
  * email authors for annotation as well
* Investigate extra RE1 duplication in bubalis on separate chromosome
* Swap out C. hircus and S. scrofa chromosomes to references with annotation
  * Genomethreader alignment of genes
  * Minimap Synteny
    * T. kanchil to M. reevesi
    * Elk to goat
    * Goat to sheep
    * P. africanus to S. scrofa
  * Download, truncate, and index annotations
    * C. hircus
    * S. scrofa
  * B. taurus chromosome regional genes aligned to T. kanchil??
* Describe write up and submit. 
