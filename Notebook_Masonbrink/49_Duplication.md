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
awk '$1=="NC_047038.1" || $1=="NC_047044.1"' GCF_011762595.1_mTurTru1.mat.Y_genomic.gff >NC_047038.1.gff
gff3sort.pl NC_047038.1.gff >SortedNC_47038.1.gff
bgzip SortedNC_47038.1.gff
tabix -p gff SortedNC_47038.1.gff.gz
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


# Restart of Duplication analysis, fixing the flaws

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


##### Align B. taurus genes to T. kanchil with genomethreader
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/01_TkanchilGenomethreader


ln -s ../../TragulusKanchilUnknownJAIOJX010000025.fasta
ln -s ../../BosTaurusChromosome6NC_037333.fasta
#copied B. taurus annotation
SortedNC_037333.1.gff

gffread -g BosTaurusChromosome6NC_037333.fasta  SortedNC_037333.1.gff -y BtaurusGenomeProteins.fasta
#remove the stop codons so genomethreader will run 
sed -i '/^>/! s/\(.*\)\.\([^\.]*$\)/\1\2/' BtaurusGenomeProteins.fasta


for f in TragulusKanchilUnknownJAIOJX010000025.fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../BtaurusGenomeProteins.fasta; ln -s ../"$f" ; ml micromamba; micromamba activate genomethreader;gth -genomic "$f"  -protein BtaurusGenomeProteins.fasta -gff3out -o "${f%.*}".aln -force -skipalignmentout";done  >gth.sh
```

### Set up use for Micromamba instead of miniconda3
```
ml micromamba
micromamba shell init -s bash -p ~/micromamba
source ~/.bashrc
export MAMBA_ROOT_PREFIX=~/.conda
micromamba activate cufflinks
```

#### Get the correct genome for C. hircus. 
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/02_SwapChircus

wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/704/415/GCF_001704415.2_ARS1.2/GCF_001704415.2_ARS1.2_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/704/415/GCF_001704415.2_ARS1.2/GCF_001704415.2_ARS1.2_genomic.gff.gz

gunzip *

#copied and pasted the four duplicated bison genes
vi ProteinQueries.fasta

for f in GCF_001704415.2_ARS1.2_genomic.fna; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../ProteinQueries.fasta; ln -s ../"$f" ; ml micromamba; micromamba activate genomethreader;gth -genomic "$f"  -protein ProteinQueries.fasta -gff3out -o "${f%.*}".aln -force -skipalignmentout";done  >gth.sh

#use the gene alignments to extract the chromosome
cd /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/02_SwapChircus/GCF_001704415.2_ARS1.2_genomic.fnadir

cdbfasta GCF_001704415.2_ARS1.2_genomic.fna

less GCF_001704415.2_ARS1.2_genomic.aln |awk 'substr($1,1,1)!="#"' |cut -f 1 |cdbyank GCF_001704415.2_ARS1.2_genomic.fna.cidx >CapraHircusChromosome06_NC_030813.1.fasta

#Format the gff for display in jbrowse

gff3sort.pl --precise --chr_order natural  GCF_001704415.2_ARS1.2_genomic.aln >SortedGCF_001704415.2_ARS1.2_genomic.gff3
sed -i '/^#/d' SortedGCF_001704415.2_ARS1.2_genomic.gff3

#rename gene alignments via note
vi SortedGCF_001704415.2_ARS1.2_genomic.gff3
bgzip SortedGCF_001704415.2_ARS1.2_genomic.gff3
tabix -p gff SortedGCF_001704415.2_ARS1.2_genomic.gff3.gz

#get native annotation for just this chromosome
awk '$1=="NC_030813.1"' GCF_001704415.2_ARS1.2_genomic.gff >CapraHircusNativeAnnotationNC_030813.gff3
gff3sort.pl --precise --chr_order natural CapraHircusNativeAnnotationNC_030813.gff3 >SortedCapraHircusNativeAnnotationNC_030813.gff3
bgzip SortedCapraHircusNativeAnnotationNC_030813.gff3
tabix -p gff SortedCapraHircusNativeAnnotationNC_030813.gff3.gz
```


##### Get the correct genome for Sus scrofa
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa

wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/003/025/GCF_000003025.6_Sscrofa11.1/GCF_000003025.6_Sscrofa11.1_genomic.gff.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/003/025/GCF_000003025.6_Sscrofa11.1/GCF_000003025.6_Sscrofa11.1_genomic.fna.gz

ln -s ../02_SwapChircus/ProteinQueries.fasta

for f in GCF_000003025.6_Sscrofa11.1_genomic.fna; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../ProteinQueries.fasta; ln -s ../"$f" ; ml micromamba; micromamba activate genomethreader;gth -genomic "$f"  -protein ProteinQueries.fasta -gff3out -o "${f%.*}".aln -force -skipalignmentout";done  >gth.sh

#use the gene alignments to extract the chromosome
cd /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa/GCF_000003025.6_Sscrofa11.1_genomic.fnadir

less GCF_000003025.6_Sscrofa11.1_genomic.aln |awk 'substr($1,1,1)!="#"' |cut -f 1 |uniq|cdbyank GCF_000003025.6_Sscrofa11.1_genomic.fna.cidx >SusScrofaChromosome_08_NC_010450.4.fasta

#rename genes via note=
vi GCF_000003025.6_Sscrofa11.1_genomic.aln
#sort
gff3sort.pl --precise --chr_order natural   GCF_000003025.6_Sscrofa11.1_genomic.aln >SortedGCF_000003025.6_Sscrofa11.1_genomic.gff3
bgzip SortedGCF_000003025.6_Sscrofa11.1_genomic.gff3
tabix -p gff SortedGCF_000003025.6_Sscrofa11.1_genomic.gff3.gz

#get the native annotation for just this chromosome
less GCF_000003025.6_Sscrofa11.1_genomic.gff |awk '$1=="NC_010450.4"' >SusScrofa_NativeAnnotationNC_010450.4.gff3
gff3sort.pl --precise --chr_order natural SusScrofa_NativeAnnotationNC_010450.4.gff3 >SortedSusScrofa_NativeAnnotationNC_010450.4.gff3
bgzip SortedSusScrofa_NativeAnnotationNC_010450.4.gff3
tabix -p gff SortedSusScrofa_NativeAnnotationNC_010450.4.gff3.gz
```

### Results of above analyses

* This duplication has happened independently multiple times
  * Or this is a common assembler error that is assembled more times incorrectly than correctly. 
* We created a phylogenetic tree of the RE1 genes that are in each of the species, some duplicated and some not.  This phylogenetic tree places the RESTA and RESTB gene models as more closely related within each species, indicating that these duplications may have occurred multiple independent times. Some of these genes may actually be identical.
* Dolphin has a third re1 duplicate that is highly identical (protein identity), but a pseudogene. Dolphin still has both of the copies in the original duplication, but this third copy did not have homology to either of the two, indicating a different evolutionary trajectory. 
* There is a core set of domains that is from 275-425aa in Bos taurus RESTA. This is zf-H2C2_5(zinc finger double doumain, pfam13465) and COG5048 (domains, which correspond the highly conserved portion of the protein alingment and to the nucleic acid binding site. The C terminus seems to be the variable portion with clade specific conservation. 
* This gene typically functions as a repressor of neuronal genes in many different cell types, and binds to NRSE (neuron restrictive silencer elements). 
* Camels duplication has gone to another site in the genome, but maintains the genomic homology of the whole duplicate region in each locus.
* One thing we cannot figure out is why the protein ML tree shows that these are recent independent duplications in each of these species rather than the more parsimonious answer of ancestral duplication.  Why would this be?

**Todo**
 * Create DNA CDS of RE1 tree to see if the multi species duplication pattern persists
  *  The result is the same with a CDS tree
 * Deposit the Bison genome to NCBI
 * Finish writing results/discussion
 * Refine duplications via dotplot and make mass dotplot figure

### Refine the duplication borders with minimap2 -- this basically refines the homology down to RE1, which is incorrect via dotplots
```
Lost this history, but I used the duplication bed files I created with the dotplots and extracted the fasta sequence.   I then used my runMinimap2.sh script to align the duplicates to each other.  This resulted in a much finer resolution of the duplication's borders.  Extracting these below
#E. robustus
sed 's/:/\t/g' ErobustusDup1_ErobustusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx EschrichtiusRobustusChromosome4NC_090827.fasta -r - >ErobustusDup1Fix.fasta
sed 's/:/\t/g' ErobustusDup1_ErobustusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx EschrichtiusRobustusChromosome4NC_090827.fasta -r - >ErobustusDup2Fix.fasta

#Bison
sed 's/:/\t/g' BisonDup1_BisonDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx BisonChromChromosome_06_pilon.fasta -r - >BisonDup1Fix.fasta
sed 's/:/\t/g' BisonDup1_BisonDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx BisonChromChromosome_06_pilon.fasta -r - >BisonDup2Fix.fasta

#BosTaurus
sed 's/:/\t/g' BtaurusDup1_BtaurusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx BosTaurusChromosome6NC_037333.fasta -r - >BtaurusDup1Fix.fasta
sed 's/:/\t/g' BtaurusDup1_BtaurusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx BosTaurusChromosome6NC_037333.fasta -r - >BtaurusDup2Fix.fasta

#Bubualis
sed 's/:/\t/g' BubalisDup1_BubalisDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx BubalisBubalisChromosome7NC_059163.fasta -r - >BbubalisDup1Fix.fasta
sed 's/:/\t/g' BubalisDup1_BubalisDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx BubalisBubalisChromosome7NC_059163.fasta -r - >BbubalisDup2Fix.fasta

#Camel
sed 's/:/\t/g' CamelDup1_CamelDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx CamelusDromedariusChromosome1NC_087436.fasta -r - >CdromendariusDup1Fix.fasta
#negative strand
sed 's/:/\t/g' CamelDup1_CamelDup2_minimap2.paf|sed 's/-/\t/1' |sed 's/-/\t/2' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx CamelusDromedariusChromosome1NC_087436.fasta -r - >CdromendariusDup2Fix.fasta

#Ccanadensis
sed 's/:/\t/g' CcanadensisDup1_CcanadensisDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx CervusCanadensisChromosome_06.fasta -r - >CcanadensisDup1Fix.fasta
sed 's/:/\t/g' CcanadensisDup1_CcanadensisDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx CervusCanadensisChromosome_06.fasta -r - >CcanadensisDup2Fix.fasta

#Chircus
sed 's/:/\t/g' ChircusDup1_ChircusDup2_minimap2.paf |sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx CapraHircusChromosome06_NC_030813.1.fasta -r - >ChircusDup1Fix.fasta
sed 's/:/\t/g' ChircusDup1_ChircusDup2_minimap2.paf |sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx CapraHircusChromosome06_NC_030813.1.fasta -r - >ChircusDup2Fix.fasta

#Hippo
sed 's/:/\t/g' HippoDup1_HippoDup2_minimap2.paf |sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx HippopotamusAmphibiusChromosome3NC_080188.fasta -r - >HamphibiusDup1Fix.fasta
sed 's/:/\t/g' HippoDup1_HippoDup2_minimap2.paf |sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx HippopotamusAmphibiusChromosome3NC_080188.fasta -r - >HamphibiusDup2Fix.fasta

#Mreevesi
sed 's/:/\t/g' MreevesiDup1_MreevesiDup2_minimap2.paf |sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx MuntiacusReevesiChromosome22NC_089270.fasta -r - >MreevesiDup1Fix.fasta
sed 's/:/\t/g' MreevesiDup1_MreevesiDup2_minimap2.paf |sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx MuntiacusReevesiChromosome22NC_089270.fasta -r - >MreevesiDup2Fix.fasta

#Oaries
sed 's/:/\t/g' OariesDup1_OariesDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx OvisAriesChromosome6NC_056059.fasta -r - >OariesDup1Fix.fasta
sed 's/:/\t/g' OariesDup1_OariesDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx OvisAriesChromosome6NC_056059.fasta -r - >OariesDup2Fix.fasta

#Pafricanus
sed 's/:/\t/g' PafricanusDup1_PafricanusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx PhacochoerusAfricanusChromosome10NC_062553.fasta -r - >PafricanusDup1Fix.fasta
sed 's/:/\t/g' PafricanusDup1_PafricanusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx PhacochoerusAfricanusChromosome10NC_062553.fasta -r - >PafricanusDup2Fix.fasta

#Sus scrofa
sed 's/:/\t/g' SscrofaDup1_SscrofaDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx SusScrofaChromosome_08_NC_010450.4.fasta -r - >SscrofaDup1Fix.fasta
sed 's/:/\t/g' SscrofaDup1_SscrofaDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx SusScrofaChromosome_08_NC_010450.4.fasta -r - >SscrofaDup2Fix.fasta

#Tkanchil
sed 's/:/\t/g' TkanchilDup1_TkanchilDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx TragulusKanchilUnknownJAIOJX010000025.fasta -r - >TkanchilDup1Fix.fasta
sed 's/:/\t/g' TkanchilDup1_TkanchilDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx TragulusKanchilUnknownJAIOJX010000025.fasta -r - >TkanchilDup2Fix.fasta

#Ttruncatus
sed 's/:/\t/g' TtruncatusDup1_TtruncatusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==1' |samtools faidx TursiopsTruncatusChromosonme4and11.fasta -r - >TtruncatusDup1Fix.fasta
sed 's/:/\t/g' TtruncatusDup1_TtruncatusDup2_minimap2.paf|sed 's/-/\t/g' |awk -F"\t" 'NR==1 {print $1":"$2+$5"-"$3-($4-$6); print $8":"$9+$12"-"$10-($11-$13)}' |awk 'NR==2' |samtools faidx TursiopsTruncatusChromosonme4and11.fasta -r - >TtruncatusDup2Fix.fasta
```

 
**How long are these duplications?**
```
paste <(for f in *Dup1.fasta ; do bioawk -c fastx '{print $name,length($seq)}' $f;done ) <(for f in  *Dup2.fasta; do bioawk -c fastx '{print $name,length($seq)}' $f;done ) |less
```
**Before Trimming with Minimap2**
| Duplication 1                            | Length (bp) | Duplication 2                            | Length (bp) |
|------------------------------------------|-------------|------------------------------------------|-------------|
| Chromosome_06_pilon:45360005-45430189    | 70185       | Chromosome_06_pilon:45509927-45559998    | 50072       |
| NC_037333.1:72170967-72231623            | 60657       | NC_037333.1:72291730-72361730            | 70001       |
| NC_059163.1:45008537-45079343            | 70807       | NC_059163.1:45159111-45229734            | 70624       |
| NC_087436.1:84039263-84160199            | 120937      | NC_087436.1:60852525-60944024            | 91500       |
| Chromosome_06:5370155-5460016            | 89862       | Chromosome_06:5510494-5580108            | 69615       |
| NC_030813.1:72760000-72810000            | 50001       | NC_030813.1:72900000-72950000            | 50001       |
| NC_090827.1:75471912-75672292            | 200381      | NC_090827.1:75681590-75862669            | 181080      |
| NC_080188.1:31237944-31388138            | 150195      | NC_080188.1:31397472-31568314            | 170843      |
| NC_089270.1:42049609-42200028            | 150420      | NC_089270.1:42200185-42350604            | 150420      |
| NC_056059.1:72898373-72960407            | 62035       | NC_056059.1:73028980-73100292            | 71313       |
| NC_062553.1:55820891-55901055            | 80165       | NC_062553.1:55960893-56041056            | 80164       |
| NC_010450.4:56030000-56110000            | 80001       | NC_010450.4:56190000-56265000            | 75001       |
| JAIOJX010000025.1:139059834-139240566    | 180733      | JAIOJX010000025.1:139248668-139441890    | 193223      |
| NC_047038.1:75749265-75940113            | 190849      | NC_047038.1:75939088-76150403            | 211316      |

**After Trimming with Minimap2 -- Inaccurate**
```
paste <(for f in *Dup1Fix.fasta ; do bioawk -c fastx '{print $name,length($seq)}' $f;done ) <(for f in  *Dup2Fix.fasta; do bioawk -c fastx '{print $name,length($seq)}' $f;done ) |less
```
| Duplication 1                            | Length (bp) | Duplication 2                            | Length (bp) |
|------------------------------------------|-------------|------------------------------------------|-------------|
| NC_059163.1:45023261-45068893            | 45633       | NC_059163.1:45162656-45206417            | 43762       |
| Chromosome_06_pilon:45373234-45416385    | 43152       | Chromosome_06_pilon:45511526-45553632    | 42107       |
| NC_037333.1:72172941-72215060            | 42120       | NC_037333.1:72310886-72354066            | 43181       |
| Chromosome_06:5381740-5421027            | 39288       | Chromosome_06:5510501-5548534            | 38034       |
| NC_087436.1:84061737-84119364            | 57628       | NC_087436.1:60877472-60935805            | 58334       |
| NC_030813.1:72762527-72802591            | 40065       | NC_030813.1:72902896-72940763            | 37868       |
| NC_090827.1:75510867-75669223            | 158357      | NC_090827.1:75718246-75855285            | 137040      |
| NC_080188.1:31268248-31380077            | 111830      | NC_080188.1:31466230-31559420            | 93191       |
| NC_089270.1:42106173-42147264            | 41092       | NC_089270.1:42233338-42275261            | 41924       |
| NC_056059.1:72907248-72950451            | 43204       | NC_056059.1:73049340-73089358            | 40019       |
| NC_062553.1:55826684-55894275            | 67592       | NC_062553.1:55979451-56039625            | 60175       |
| NC_010450.4:56033912-56109244            | 75333       | NC_010450.4:56192578-56259147            | 66570       |
| JAIOJX010000025.1:139148589-139182348    | 33760       | JAIOJX010000025.1:139348582-139375243    | 26662       |
| NC_047038.1:75845547-75902895            | 57349       | NC_047038.1:76054814-76116298            | 61485       |


**Online BLASTn to get overall similarity Dup1 vs Dup2**

```

Description Max Score Total Score Query Cover E value Per. Ident  Acc. Len  Accession
B. bison  Chromosome_06_pilon:45509927-45559998 	8370 	72672 	60% 	0.0 	82.68% 	50072 	Query_6692841 Bisbis_gene14090,Bisbis_gene14091,Bisbis_gene14089,Bisbis_gene14092,Bisbis_gene14093
B. taurus  NC_037333.1:72291730-72361730 	7668 	1.062e+05 	66% 	0.0 	83.99% 	70001 	Query_307395  gene-RESTB,gene-RESTA,gene-POLR2B,gene-RESTA,gene-NOA1A
B. bubalis  NC_059163.1:45159111-45229734 	7816 	1.221e+05 	68% 	0.0 	84.41% 	70624 	Query_7601067 gene-POLR2B,gene-LOC102398905,gene-LOC123334414,gene-LOC102398050,gene-LOC123334415,gene-REST
C. dromendarius  NC_087436.1:60852525-60944024 	10051 	93528 	68% 	0.0 	86.53% 	91500 	Query_8019157 gene-TRNAP-AGG-5,gene-LOC105091603,gene-LOC105091557,gene-SPINK2,gene-LOC105102812,gene-LOC105091800,gene-POLR2B
C. canadensis Chromosome_06:5510494-5580108 	7768 	72027 	55% 	0.0 	83.72% 	69615 	Query_195577 NOA1_Fragment_mRNA5158,RE1_Full_mRNA5159,NOA1_Full_mRNA5156
C. hircus  NC_030813.1:72900000-72950000 	7570 	56105 	74% 	0.0 	83.66% 	50001 	Query_490477  gene-LOC102180114,gene-LOC102180384,gene-LOC102181107,gene-NOA1,gene-POLR2B
E. robustus  NC_090827.1:75681590-75862669 	12783 	1.034e+06 	75% 	0.0 	89.61% 	181080 	Query_2247989 gene-LOC137763736,gene-TRNAR-UCU-14,gene-LOC137764147,gene-LOC137764148,gene-POLR2B,gene-TRNAA-UGC-7,gene-LOC137763739,gene-LOC137764148,gene-LOC137764150
H. amphibius   	NC_080188.1:31397472-31568314 	7034 	5.075e+05 	79% 	0.0 	88.50% 	170843 	Query_840253  gene-LOC130850506,gene-LOC130850065,gene-POLR2B,gene-LOC130849151,gene-POLR2B,gene-LOC130847926,gene-LOC130848279,gene-LOC130848280,gene-LOC130848278
M. reevesi  NC_089270.1:42200185-42350604 	7389 	3.638e+05 	53% 	0.0 	83.89% 	150420 	Query_2026511 gene-IGFBP7,gene-LOC136153033,gene-LOC136153037,gene-LOC136152661,gene-POLR2B,gene-NOA1,gene-SPINK2,gene-LOC136153036,gene-REST
O. aries   	NC_056059.1:73028980-73100292 	7726 	1.096e+05 	66% 	0.0 	84.24% 	71313 	Query_3839119 gene-REST,gene-LOC101111099,gene-LOC114115373,gene-LOC101111633,gene-LOC101111099,gene-POLR2B
P. africanus   	NC_062553.1:55960893-56041056 	7243 	7.297e+05 	69% 	0.0 	99.27% 	80164 	Query_2463355 gene-LOC125137537,gene-LOC125137533,gene-LOC125137532,gene-LOC125137534,gene-LOC125137531,gene-LOC125137532
S. scrofa  	NC_010450.4:56190000-56265000 	7342 	7.091e+05 	74% 	0.0 	99.90% 	75001 	Query_4417747 gene-LOC110261959,gene-REST,gene-LOC100626988,gene-LOC100621006,gene-LOC110262108,gene-POLR2B,gene-LOC100621006,gene-LOC100621115
T. kanchil  JAIOJX010000025.1:139248668-139441890 	3544 	7.333e+05 	55% 	0.0 	97.34% 	193223 	Query_3005027 evm.model.HiC_scaffold_16.522,evm.model.HiC_scaffold_16.521,evm.model.HiC_scaffold_16.520,evm.model.HiC_scaffold_16.523,evm.model.HiC_scaffold_16.524,evm.model.HiC_scaffold_16.525
T. truncatus  NC_047038.1:75939088-76150403 	9317 	1.059e+06 	77% 	0.0 	88.32% 	211316 	Query_4755651 gene-SPINK2,gene-LOC109548828,gene-LOC109548827,gene-LOC101325642,gene-LOC109552418,gene-LOC117312412,gene-LOC101338655,gene-LOC101318802
```

**Get overlapping gene lists for each species duplications**
```
bedtools intersect -wo -a Btaurus.bed -b ../02_Annotations4Duplication/SortedNC_037333.1.gff.gz |awk '$6=="gene"' |cut -f 12 |sed 's/;/\t/g' |cut -f 1 |sed 's/ID=//g' |tr "\n" "," |less
gene-RESTB,gene-RESTA,gene-POLR2B,gene-RESTA,gene-NOA1A
```

| Species | Subject | Subject_Length | Query | Query_Length | Query_Cover | Identity | Genes_Affected |
|---|---|---|---|---|---|---|---|
| B. bison | Chromosome_06_pilon:45360005-45430189 | 70185 | Chromosome_06_pilon:45509927-45559998 | 50072 | 60% | 82.68% | Bisbis_gene14090,Bisbis_gene14091,Bisbis_gene14089,Bisbis_gene14092,Bisbis_gene14093 |
| B. taurus | NC_037333.1:72170967-72231623 | 60657 | NC_037333.1:72291730-72361730 | 70001 | 66% | 83.99% | gene-RESTB,gene-RESTA,gene-POLR2B,gene-RESTA,gene-NOA1A |
| B. bubalis | NC_059163.1:45008537-45079343 | 70807 | NC_059163.1:45159111-45229734 | 70624 | 68% | 84.41% | gene-POLR2B,gene-LOC102398905,gene-LOC123334414,gene-LOC102398050,gene-LOC123334415,gene-REST |
| C. dromendarius | NC_087436.1:84039263-84160199 | 120937 | NC_087436.1:60852525-60944024 | 91500 | 68% | 86.53% | gene-TRNAP-AGG-5,gene-LOC105091603,gene-LOC105091557,gene-SPINK2,gene-LOC105102812,gene-LOC105091800,gene-POLR2B |
| C. canadensis | Chromosome_06:5370155-5460016 | 89862 | Chromosome_06:5510494-5580108 | 69615 | 55% | 83.72% | NOA1_Fragment_mRNA5158,RE1_Full_mRNA5159,NOA1_Full_mRNA5156 |
| C. hircus | NC_030813.1:72760000-72810000 | 50001 | NC_030813.1:72900000-72950000 | 50001 | 74% | 83.66% | gene-LOC102180114,gene-LOC102180384,gene-LOC102181107,gene-NOA1,gene-POLR2B |
| E. robustus | NC_090827.1:75471912-75672292 | 200381 | NC_090827.1:75681590-75862669 | 181080 | 75% | 89.61% | gene-LOC137763736,gene-TRNAR-UCU-14,gene-LOC137764147,gene-LOC137764148,gene-POLR2B,gene-TRNAA-UGC-7,gene-LOC137763739,gene-LOC137764148,gene-LOC137764150 |
| H. amphibius | NC_080188.1:31237944-31388138 | 150195 | NC_080188.1:31397472-31568314 | 170843 | 79% | 88.50% | gene-LOC130850506,gene-LOC130850065,gene-POLR2B,gene-LOC130849151,gene-POLR2B,gene-LOC130847926,gene-LOC130848279,gene-LOC130848280,gene-LOC130848278 |
| M. reevesi | NC_089270.1:42049609-42200028 | 150420 | NC_089270.1:42200185-42350604 | 150420 | 53% | 83.89% | gene-IGFBP7,gene-LOC136153033,gene-LOC136153037,gene-LOC136152661,gene-POLR2B,gene-NOA1,gene-SPINK2,gene-LOC136153036,gene-REST |
| O. aries | NC_056059.1:72898373-72960407 | 62035 | NC_056059.1:73028980-73100292 | 71313 | 66% | 84.24% | gene-REST,gene-LOC101111099,gene-LOC114115373,gene-LOC101111633,gene-LOC101111099,gene-POLR2B |
| P. africanus | NC_062553.1:55820891-55901055 | 80165 | NC_062553.1:55960893-56041056 | 80164 | 69% | 99.27% | gene-LOC125137537,gene-LOC125137533,gene-LOC125137532,gene-LOC125137534,gene-LOC125137531,gene-LOC125137532 |
| S. scrofa | NC_010450.4:56030000-56110000 | 80001 | NC_010450.4:56190000-56265000 | 75001 | 74% | 99.90% | gene-LOC110261959,gene-REST,gene-LOC100626988,gene-LOC100621006,gene-LOC110262108,gene-POLR2B,gene-LOC100621006,gene-LOC100621115 |
| T. kanchil | JAIOJX010000025.1:139059834-139240566 | 180733 | JAIOJX010000025.1:139248668-139441890 | 193223 | 55% | 97.34% | evm.model.HiC_scaffold_16.522,evm.model.HiC_scaffold_16.521,evm.model.HiC_scaffold_16.520,evm.model.HiC_scaffold_16.523,evm.model.HiC_scaffold_16.524,evm.model.HiC_scaffold_16.525 |
| T. truncatus | NC_047038.1:75749265-75940113 | 190849 | NC_047038.1:75939088-76150403 | 211316 | 77% | 88.32% | gene-SPINK2,gene-LOC109548828,gene-LOC109548827,gene-LOC101325642,gene-LOC109552418,gene-LOC117312412,gene-LOC101338655,gene-LOC101318802 |



# Repeats: what kind of repeats are enriched in these genome duplications

Siva created repeatmodeler tracks for each species, so need to identify the most abundant repeat and if there are TE's surrounding this duplication. 

### get the stats of repeats in the duplication

**Bubalis**
```
bedtools intersect -wo -a ../01_Duplications4JB/Bbubalis.bed -b BubalisBubalisChromosome7NC_059163.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     15 Motif:rnd-1_family-0#LINE/RTE-BovB
      7 Motif:rnd-1_family-28#SINE/tRNA
      6 Motif:rnd-1_family-26#LINE/RTE-BovB
      5 Motif:rnd-1_family-41#SINE/tRNA
      5 Motif:rnd-2_family-22#SINE/MIR
      5 Motif:rnd-4_family-491#DNA/TcMar-Tigger
      5 Motif:rnd-4_family-492#DNA/TcMar-Tigger
      4 Motif:rnd-1_family-24#SINE/tRNA
      4 Motif:rnd-1_family-5#LINE/RTE-BovB
      4 Motif:rnd-1_family-81#SINE/tRNA
```

**Bison**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Bison.bed -b BisonChromChromosome_06_pilon.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     11 Motif:rnd-1_family-0#LINE/RTE-BovB
     10 Motif:rnd-1_family-20#SINE/tRNA
      7 Motif:rnd-1_family-13#Unknown
      6 Motif:rnd-4_family-1992#DNA/TcMar-Tigger
      5 Motif:rnd-1_family-14#SINE/tRNA
      4 Motif:rnd-1_family-15#SINE/tRNA
      4 Motif:rnd-1_family-63#DNA/TcMar-Mariner
      4 Motif:rnd-2_family-45#SINE/MIR
      3 Motif:rnd-1_family-1#LINE/L1
      3 Motif:rnd-1_family-12#LINE/RTE-BovB
```

**Cattle**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Btaurus.bed -b BosTaurusChromosome6NC_037333.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     13 Motif:rnd-1_family-0#LINE/RTE-BovB
      9 Motif:rnd-1_family-31#SINE/tRNA
      7 Motif:rnd-1_family-1#LINE/L1
      7 Motif:rnd-1_family-10#SINE/tRNA
      7 Motif:rnd-4_family-445#DNA/TcMar-Tigger
      6 Motif:rnd-1_family-33#SINE/tRNA
      6 Motif:rnd-1_family-4#LINE/RTE-BovB
      5 Motif:rnd-1_family-46#LINE/RTE-BovB
      4 Motif:rnd-1_family-11#LINE/RTE-BovB
      4 Motif:rnd-1_family-5#LINE/RTE-BovB
```
**C canadensis**
```
bedtools intersect -wo -a ../01_Duplications4JB/Ccanadensis.bed -b CervusCanadensisChromosome_06.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     15 Motif:rnd-1_family-0#LINE/L1
     12 Motif:rnd-1_family-2#LINE
     10 Motif:rnd-1_family-1#LINE/RTE-BovB
      8 Motif:rnd-1_family-4#LINE/L1
      7 Motif:rnd-1_family-9#LINE/L1
      6 Motif:rnd-1_family-5#LINE/RTE-BovB
      6 Motif:rnd-3_family-125#LINE/L1
      5 Motif:rnd-1_family-21#SINE/tRNA
      5 Motif:rnd-1_family-22#SINE/tRNA
      5 Motif:rnd-1_family-60#Simple_repeat
```
**C. dromedarius**
```
bedtools intersect -wo -a ../01_Duplications4JB/Cdromendarius.bed -b CamelusDromedariusChromosome1NC_087436.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
14 Motif:rnd-1_family-0#LINE/L1
     13 Motif:rnd-2_family-9#SINE/MIR
      7 Motif:rnd-1_family-2#LINE/L1
      7 Motif:rnd-2_family-1#LINE/L2
      6 Motif:rnd-1_family-7#SINE/ID
      6 Motif:rnd-2_family-127#DNA/TcMar-Mariner
      6 Motif:rnd-3_family-1357#LTR/ERV1
      5 Motif:rnd-1_family-27#DNA/hAT-Charlie
      5 Motif:rnd-1_family-76#SINE/ID
      5 Motif:rnd-4_family-2150#DNA/TcMar-Tigger
```
**C. hircus**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Chircus.bed -b CapraHircusChromosome06_NC_030813.1.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
      8 Motif:rnd-1_family-0#LINE/RTE-BovB
      7 Motif:rnd-1_family-12#SINE/tRNA
      6 Motif:rnd-1_family-22#SINE/tRNA
      5 Motif:rnd-1_family-32#SINE/tRNA
      5 Motif:rnd-4_family-1826#DNA/TcMar-Tigger
      5 Motif:rnd-4_family-676#DNA/TcMar-Tigger
      4 Motif:rnd-3_family-246#DNA/hAT-Charlie
      3 Motif:rnd-1_family-2#LINE/L1
      3 Motif:rnd-1_family-3#SINE/tRNA
      3 Motif:rnd-1_family-81#LINE/RTE-BovB
```
**E. robustus**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Erobustus.bed -b EschrichtiusRobustusChromosome4NC_090827.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     38 Motif:rnd-1_family-11#SINE/tRNA
     29 Motif:rnd-1_family-1#LINE/L1
     27 Motif:rnd-1_family-7#SINE/tRNA
     26 Motif:rnd-1_family-2#SINE/tRNA
     21 Motif:rnd-1_family-0#LINE/L1
     14 Motif:rnd-1_family-5#SINE/tRNA
     13 Motif:rnd-1_family-34#SINE/tRNA
     12 Motif:rnd-2_family-204#SINE/MIR
      9 Motif:rnd-1_family-38#DNA/TcMar-Mariner
      9 Motif:rnd-2_family-260#DNA/hAT-Charlie
```

**H. amphibius**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Hamphibius.bed -b HippopotamusAmphibiusChromosome3NC_080188.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     62 Motif:rnd-1_family-0#SINE/tRNA
     31 Motif:rnd-1_family-6#LINE/L1
     11 Motif:rnd-1_family-43#SINE/tRNA
     10 Motif:rnd-1_family-23#SINE/tRNA
     10 Motif:rnd-1_family-3#LINE/L1
      9 Motif:rnd-1_family-18#LINE/L1
      9 Motif:rnd-2_family-156#DNA/TcMar-Mariner
      8 Motif:rnd-1_family-1#LINE/L1
      8 Motif:rnd-1_family-120#SINE/tRNA
      8 Motif:rnd-1_family-2#LINE/L1
```
**M. reevesi**
```
bedtools intersect -wo -a ../01_Duplications4JB/Mreevesi.bed -b MuntiacusReevesiChromosome22NC_089270.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     26 Motif:rnd-1_family-24#LINE
     23 Motif:rnd-1_family-0#LINE/RTE-BovB
     17 Motif:rnd-1_family-1#LINE
     16 Motif:rnd-1_family-11#DNA/TcMar-Tigger
     16 Motif:rnd-1_family-37#SINE/tRNA
     13 Motif:rnd-1_family-4#SINE/tRNA
     13 Motif:rnd-1_family-5#LINE/L1
     13 Motif:rnd-1_family-51#SINE/tRNA
     12 Motif:rnd-1_family-9#LINE/L1
     10 Motif:rnd-1_family-14#LINE/RTE-BovB
```

**O. aries**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Oaries.bed -b OvisAriesChromosome6NC_056059.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     10 Motif:rnd-1_family-3#LINE/L1
      9 Motif:rnd-1_family-1#Unknown
      8 Motif:rnd-1_family-13#SINE/tRNA
      7 Motif:rnd-1_family-0#LINE/RTE-BovB
      7 Motif:rnd-4_family-1524#DNA/TcMar-Tigger
      5 Motif:rnd-1_family-4#LINE/RTE-BovB
      5 Motif:rnd-1_family-5#LINE/RTE-BovB
      5 Motif:rnd-1_family-60#SINE/tRNA
      5 Motif:rnd-2_family-38#SINE/MIR
      4 Motif:rnd-1_family-18#SINE/tRNA
```

**P. africanus**
```
bedtools intersect -wo -a ../01_Duplications4JB/Pafricanus.bed -b PhacochoerusAfricanusChromosome10NC_062553.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     32 Motif:rnd-1_family-26#SINE/tRNA
     20 Motif:rnd-1_family-5#SINE/tRNA
     15 Motif:rnd-1_family-6#SINE/tRNA
     12 Motif:rnd-1_family-10#SINE/tRNA
     11 Motif:rnd-1_family-48#LINE/L1
     10 Motif:rnd-1_family-0#SINE/tRNA
      8 Motif:rnd-1_family-11#SINE/tRNA
      6 Motif:rnd-1_family-12#SINE/tRNA
      6 Motif:rnd-1_family-16#SINE/tRNA
      6 Motif:rnd-1_family-3#LINE/L1
```

**Sus scrofa**
```
bedtools intersect -wo -a SusScrofaNoCompressDuplication.bed -b SusScrofaChromosome_08_NC_010450.4.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     35 Motif:rnd-1_family-0#SINE/tRNA
     26 Motif:rnd-1_family-1#SINE/tRNA
     26 Motif:rnd-1_family-6#SINE/tRNA
     16 Motif:rnd-1_family-2#SINE/tRNA
     11 Motif:rnd-1_family-4#SINE/tRNA
     10 Motif:rnd-1_family-26#SINE/tRNA
      8 Motif:rnd-1_family-12#SINE/tRNA
      8 Motif:rnd-4_family-59#DNA/TcMar-Tigger
      7 Motif:rnd-1_family-40#SINE/tRNA
      6 Motif:rnd-1_family-15#LINE/L1
```
**T. kanchil**
```
 bedtools intersect -wo -a ../01_Duplications4JB/Tkanchil.bed -b TragulusKanchilUnknownJAIOJX010000025.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |he
ad
     30 Motif:rnd-1_family-0#SINE/tRNA
     30 Motif:rnd-1_family-4#LINE/L1
     28 Motif:rnd-1_family-5#SINE/tRNA
     24 Motif:rnd-1_family-47#SINE/tRNA
     21 Motif:rnd-5_family-392#DNA/TcMar-Tigger
     20 Motif:rnd-1_family-7#SINE/tRNA
     18 Motif:rnd-1_family-2#LINE/RTE-BovB
     15 Motif:rnd-1_family-35#LINE/RTE-BovB
     13 Motif:rnd-1_family-180#Unknown
     11 Motif:rnd-1_family-18#SINE/tRNA
```

**T truncatus**
```
bedtools intersect -wo -a ../01_Duplications4JB/Ttruncatus.bed -b TursiopsTruncatusChromosome4and11.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     64 Motif:rnd-1_family-2#SINE/tRNA
     48 Motif:rnd-1_family-0#SINE/tRNA
     25 Motif:rnd-1_family-3#LINE/L1
     22 Motif:rnd-1_family-1#SINE/MIR
     21 Motif:rnd-1_family-10#SINE/tRNA
     14 Motif:rnd-1_family-25#SINE/tRNA
     12 Motif:rnd-1_family-5#LINE/L1
     11 Motif:rnd-1_family-13#SINE/tRNA
     10 Motif:rnd-4_family-171#LINE/L1
     10 Motif:rnd-4_family-81#DNA/TcMar-Tigger
```

**E asinus non duplicated region**
```
 bedtools intersect -wo -a Easinus_RE1NOA1_Region.bed -b EquusAsinusChromosome3NC_052179.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
      6 Motif:rnd-1_family-4#SINE/tRNA
      5 Motif:rnd-1_family-11#SINE/tRNA
      5 Motif:rnd-1_family-2#SINE/tRNA
      5 Motif:rnd-1_family-34#LINE/L1
      4 Motif:rnd-1_family-10#SINE/tRNA
      4 Motif:rnd-1_family-12#SINE/tRNA
      4 Motif:rnd-1_family-17#SINE/tRNA
      4 Motif:rnd-1_family-24#SINE/tRNA
      4 Motif:rnd-1_family-7#LINE/L1
      3 Motif:rnd-1_family-107#SINE/MIR
```

**C wagneri non duplicated region**
```
bedtools intersect -wo -a Cwagneri_RE1NOA1_Region.bed -b CatagonusWagneriUnknownPVHT020000886.fasta.out.mod.gff |cut -f 12 |awk '{print $2}' |sed 's/"//g' |sort|uniq -c |sort -k1,1nr |head
     46 Motif:rnd-1_family-1#SINE/tRNA
     40 Motif:rnd-1_family-0#SINE/tRNA
     26 Motif:rnd-1_family-24#SINE/tRNA
     16 Motif:rnd-1_family-4#SINE/tRNA
      8 Motif:rnd-1_family-7#SINE/tRNA
      7 Motif:rnd-1_family-11#SINE/tRNA
      7 Motif:rnd-1_family-23#SINE/tRNA
      7 Motif:rnd-1_family-3#LINE/L1
      7 Motif:rnd-1_family-59#SINE/tRNA
      6 Motif:rnd-1_family-5#SINE/tRNA

```



### Convert all repeats to jbrowse

```
for f in *out.gff; do awk  'BEGIN {-OFS"\t"} {print $1,$2,"mRNA",$4,$5,$6,$7,$8,$9"="$10}' $f |tr " " "\t" >Sorted${f};done
for f in Sorted*out.gff; do gff3sort.pl $f >${f%.*}.gff3 ;done
conda activate tabix
for f in Sorted*out.gff3; do bgzip $f;done
for f in Sorted*out.gff3.gz; do tabix -p gff $f;done
```



# Do we have the same types of repeats on the outside border of this duplication and is it common across multiple species and is it the same repeat every time. 

**10kb**
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/02_RepeatsOnBorders

#softlink chromosome fastas and fai
for f in ../*fasta; do ln -s $f;done
for f in ../*fasta.fai; do ln -s $f;done

#The S. scrofa and C. hircus genomes were not updated to the preferred versions, so had to unlink those and their indices. 
ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/02_SwapChircus/GCF_001704415.2_ARS1.2_genomic.fna ChircusUpdatedGenomeGCF_001704415.2_ARS1.2_genomic.fasta
samtools faidx ChircusUpdatedGenomeGCF_001704415.2_ARS1.2_genomic.fasta
ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa/GCF_000003025.6_Sscrofa11.1_genomic.fna SscrofaUpdateGenomeGCF_000003025.6_Sscrofa11.1_genomic.fasta
samtools faidx SscrofaUpdateGenomeGCF_000003025.6_Sscrofa11.1_genomic.fasta


samtools faidx  BisonChromChromosome_06_pilon.fasta Chromosome_06_pilon:45350005-45360005 >B.bisonDup1.fasta
samtools faidx  BisonChromChromosome_06_pilon.fasta Chromosome_06_pilon:45559998-45569998 >B.bisonDup2.fasta
samtools faidx  BosTaurusChromosome6NC_037333.fasta NC_037333.1:72160967-72170967 >B.taurusDup1.fasta
samtools faidx  BosTaurusChromosome6NC_037333.fasta NC_037333.1:72361730-72371730 >B.taurusDup2.fasta
samtools faidx  BubalisBubalisChromosome7NC_059163.fasta NC_059163.1:44998537-45008537 >B.bubalisDup1.fasta
samtools faidx  BubalisBubalisChromosome7NC_059163.fasta NC_059163.1:45229734-45239734 >B.bubalisDup2.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:84029263-84039263 >C.dromendariusADup1.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:84160199-84170199 >C.dromendariusADup2.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:60842525-60852525 >C.dromendariusBDup1.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:60949024-60959024 >C.dromendariusBDup2.fasta
samtools faidx  CervusCanadensisChromosome_06.fasta Chromosome_06:5360155-5370155 >C.canadensisDup1.fasta
samtools faidx  CervusCanadensisChromosome_06.fasta Chromosome_06:5580108-5590108 >C.canadensisDup2.fasta
samtools faidx  ChircusUpdatedGenomeGCF_001704415.2_ARS1.2_genomic.fasta NC_030813.1:72750000-72760000 >C.hircusDup1.fasta
samtools faidx  ChircusUpdatedGenomeGCF_001704415.2_ARS1.2_genomic.fasta NC_030813.1:72950000-72960000 >C.hircusDup2.fasta
samtools faidx  EschrichtiusRobustusChromosome4NC_090827.fasta NC_090827.1:75461912-75471912 >E.robustusDup1.fasta
samtools faidx  EschrichtiusRobustusChromosome4NC_090827.fasta NC_090827.1:75862669-75872669 >E.robustusDup2.fasta
samtools faidx  HippopotamusAmphibiusChromosome3NC_080188.fasta NC_080188.1:31227944-31237944 >H.amphibiusDup1.fasta
samtools faidx  HippopotamusAmphibiusChromosome3NC_080188.fasta NC_080188.1:31568314-31578314 >H.amphibiusDup2.fasta
samtools faidx  MuntiacusReevesiChromosome22NC_089270.fasta NC_089270.1:42039609-42049609 >M.reevesiDup1.fasta
samtools faidx  MuntiacusReevesiChromosome22NC_089270.fasta NC_089270.1:42350604-42360604 >M.reevesiDup2.fasta
samtools faidx  OvisAriesChromosome6NC_056059.fasta NC_056059.1:72888373-72898373 >O.ariesDup1.fasta
samtools faidx  OvisAriesChromosome6NC_056059.fasta NC_056059.1:73100292-73110292 >O.ariesDup2.fasta
samtools faidx  PhacochoerusAfricanusChromosome10NC_062553.fasta NC_062553.1:55810891-55820891 >P.africanusDup1.fasta
samtools faidx  PhacochoerusAfricanusChromosome10NC_062553.fasta NC_062553.1:56041056-56051056 >P.africanusDup2.fasta
samtools faidx  SscrofaUpdateGenomeGCF_000003025.6_Sscrofa11.1_genomic.fasta NC_010450.4:56020000-56030000 >S.scrofaDup1.fasta
samtools faidx  SscrofaUpdateGenomeGCF_000003025.6_Sscrofa11.1_genomic.fasta NC_010450.4:56265000-56275000 >S.scrofaDup2.fasta
samtools faidx  TragulusKanchilUnknownJAIOJX010000025.fasta JAIOJX010000025.1:139049834-139059834 >T.kanchilDup1.fasta
samtools faidx  TragulusKanchilUnknownJAIOJX010000025.fasta JAIOJX010000025.1:139441890-139451890 >T.kanchilDup2.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047038.1:75739265-75749265 >T.truncatusADup1.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047038.1:76150403-76160403 >T.truncatusADup2.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047044.1:51934744-51944744 >T.truncatusBDup1.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047044.1:51947847-51957847 >T.truncatusBDup2.fasta
samtools faidx  CatagonusWagneriUnknownPVHT020000886.fasta PVHT020000886.1:30350000-30360000 >C.wagneriNonDup1.fasta
samtools faidx  CatagonusWagneriUnknownPVHT020000886.fasta PVHT020000886.1:30540000-30550000 >C.wagneriNonDup2.fasta
samtools faidx  EquusAsinusChromosome3NC_052179.fasta NC_052179.1:141660000-141670000 >E.asinusNonDup1.fasta
samtools faidx  EquusAsinusChromosome3NC_052179.fasta NC_052179.1:141740000-141750000 >E.asinusNonDup2.fasta


#make blast databases of 10kb Dup1.fasta
for f in *Dup1.fasta; do makeblastdb -in $f -dbtype nucl ; done

#run a standard blast to Dup2.fasta
for f in *Dup1.fasta; do echo "blastn -db "${f}" -query "$f" -num_threads 8 -outfmt 6 -out "${f%.*}"_"${f%.*}".blastout" ; done |sed 's/Dup1.fasta/Dup2.fasta/2' |sed 's/Dup1/Dup2/3' >blasts.sh

#extract the coordinates that are matching relative to the extracted coordinates in the subject and query names. 

for f in *blastout; do sh reformat_blast_coords.sh -i $f -o ${f}.coords;done

reformat_blast_coords.sh
############################################################################################
#!/bin/bash

# Help message
usage() {
  echo "Usage: $0 -i input_file [-o output_file]"
  echo "  -i    Input BLAST outfmt 6 file with extended query/subject ID format (e.g. NC_...:start-end)"
  echo "  -o    Optional output file (default: stdout)"
  exit 1
}

# Parse arguments
while getopts ":i:o:" opt; do
  case ${opt} in
    i ) input_file=$OPTARG ;;
    o ) output_file=$OPTARG ;;
    * ) usage ;;
  esac
done

# Check required arguments
if [[ -z "$input_file" ]]; then
  usage
fi

# AWK command
awk_script='
BEGIN { FS = "\t" }
{
  split($1, qpos, "[:-]");
  split($2, spos, "[:-]");

  q_start = qpos[2] + $7 - 1;
  q_end   = qpos[2] + $8 - 1;
  if (q_start > q_end) { tmp = q_start; q_start = q_end; q_end = tmp }

  s_start = spos[2] + $9 - 1;
  s_end   = spos[2] + $10 - 1;
  if (s_start > s_end) { tmp = s_start; s_start = s_end; s_end = tmp }

  printf "%s:%d-%d\t%s:%d-%d\n", qpos[1], q_start, q_end, spos[1], s_start, s_end
}'

# Run AWK and handle output
if [[ -n "$output_file" ]]; then
  awk "$awk_script" "$input_file" > "$output_file"
else
  awk "$awk_script" "$input_file"
fi
############################################################################################

#Calculate sum of 10kb borders that match
paste <(for f in *coords; do ls $f;done ) <(for f in *coords; do less $f |awk 'BEGIN{FS = "\t"; sum=0}{ split($1,qpos, "[:-]"); if(qpos[2]<qpos[3]) {sum += qpos[3]-qpos[2]} else {sum += qpos[2]-qpos[3]} }END{print sum}' ;done )  <(for f in *coords; do less $f |awk 'BEGIN{FS = "\t"; sum=0}{ split($2,qpos, "[:-]"); if(qpos[2]<qpos[3]) {sum += qpos[3]-qpos[2]} else {sum += qpos[2]-qpos[3]} }END{print sum}' ;done ) |less 
```

**25kb**

```bash
samtools faidx  BisonChromChromosome_06_pilon.fasta Chromosome_06_pilon:45335005-45360005 >B.bison25kbDup1.fasta
samtools faidx  BisonChromChromosome_06_pilon.fasta Chromosome_06_pilon:45559998-45584998 >B.bison25kbDup2.fasta
samtools faidx  BosTaurusChromosome6NC_037333.fasta NC_037333.1:72145967-72170967 >B.taurus25kbDup1.fasta
samtools faidx  BosTaurusChromosome6NC_037333.fasta NC_037333.1:72361730-72386730 >B.taurus25kbDup2.fasta
samtools faidx  BubalisBubalisChromosome7NC_059163.fasta NC_059163.1:44983537-45008537 >B.bubalis25kbDup1.fasta
samtools faidx  BubalisBubalisChromosome7NC_059163.fasta NC_059163.1:45229734-45254734 >B.bubalis25kbDup2.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:84014263-84039263 >C.dromendariusA25kDup1.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:84160199-84185199 >C.dromendariusA25kDup2.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:60827525-60852525 >C.dromendariusB25kDup1.fasta
samtools faidx  CamelusDromedariusChromosome1NC_087436.fasta NC_087436.1:60949024-60974024 >C.dromendariusB25kDup2.fasta
samtools faidx  CervusCanadensisChromosome_06.fasta Chromosome_06:5345155-5370155 >C.canadensis25kbDup1.fasta
samtools faidx  CervusCanadensisChromosome_06.fasta Chromosome_06:5580108-5605108 >C.canadensis25kbDup2.fasta
samtools faidx  ChircusUpdatedGenomeGCF_001704415.2_ARS1.2_genomic.fasta NC_030813.1:72735000-72760000 >C.hircus25kbDup1.fasta
samtools faidx  ChircusUpdatedGenomeGCF_001704415.2_ARS1.2_genomic.fasta NC_030813.1:72950000-72975000 >C.hircus25kbDup2.fasta
samtools faidx  EschrichtiusRobustusChromosome4NC_090827.fasta NC_090827.1:75446912-75471912 >E.robustus25kbDup1.fasta
samtools faidx  EschrichtiusRobustusChromosome4NC_090827.fasta NC_090827.1:75862669-75887669 >E.robustus25kbDup2.fasta
samtools faidx  HippopotamusAmphibiusChromosome3NC_080188.fasta NC_080188.1:31212944-31237944 >H.amphibius25kbDup1.fasta
samtools faidx  HippopotamusAmphibiusChromosome3NC_080188.fasta NC_080188.1:31568314-31593314 >H.amphibius25kbDup2.fasta
samtools faidx  MuntiacusReevesiChromosome22NC_089270.fasta NC_089270.1:42024609-42049609 >M.reevesi25kbDup1.fasta
samtools faidx  MuntiacusReevesiChromosome22NC_089270.fasta NC_089270.1:42350604-42375604 >M.reevesi25kbDup2.fasta
samtools faidx  OvisAriesChromosome6NC_056059.fasta NC_056059.1:72873373-72898373 >O.aries25kbDup1.fasta
samtools faidx  OvisAriesChromosome6NC_056059.fasta NC_056059.1:73100292-73125292 >O.aries25kbDup2.fasta
samtools faidx  PhacochoerusAfricanusChromosome10NC_062553.fasta NC_062553.1:55795891-55820891 >P.africanus25kbDup1.fasta
samtools faidx  PhacochoerusAfricanusChromosome10NC_062553.fasta NC_062553.1:56041056-56066056 >P.africanus25kbDup2.fasta
samtools faidx  SscrofaUpdateGenomeGCF_000003025.6_Sscrofa11.1_genomic.fasta NC_010450.4:56005000-56030000 >S.scrofa25kbDup1.fasta
samtools faidx  SscrofaUpdateGenomeGCF_000003025.6_Sscrofa11.1_genomic.fasta NC_010450.4:56265000-56290000 >S.scrofa25kbDup2.fasta
samtools faidx  TragulusKanchilUnknownJAIOJX010000025.fasta JAIOJX010000025.1:139034834-139059834 >T.kanchil25kbDup1.fasta
samtools faidx  TragulusKanchilUnknownJAIOJX010000025.fasta JAIOJX010000025.1:139441890-139466890 >T.kanchil25kbDup2.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047038.1:75724265-75749265 >T.truncatusA25kbDup1.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047038.1:76150403-76175403 >T.truncatusA25kbDup2.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047044.1:51919744-51944744 >T.truncatusB25kbDup1.fasta
samtools faidx  TursiopsTruncatusChromosome4and11.fasta NC_047044.1:51947847-51972847 >T.truncatusB25kbDup2.fasta
samtools faidx  CatagonusWagneriUnknownPVHT020000886.fasta PVHT020000886.1:30335000-30360000 >C.wagneriNon25kbDup1.fasta
samtools faidx  CatagonusWagneriUnknownPVHT020000886.fasta PVHT020000886.1:30540000-30565000 >C.wagneriNon25kbDup2.fasta
samtools faidx  EquusAsinusChromosome3NC_052179.fasta NC_052179.1:141645000-141670000 >E.asinusNon25kbDup1.fasta
samtools faidx  EquusAsinusChromosome3NC_052179.fasta NC_052179.1:141740000-141765000 >E.asinusNon25kbDup2.fasta

#Run the blast
for f in *25kbDup1.fasta; do makeblastdb -in $f -dbtype nucl;done
for f in *25kbDup1.fasta; do echo "blastn -db "${f}" -query "$f" -num_threads 8 -outfmt 6 -out "${f%.*}"_"${f%.*}".blastout" ; done |sed 's/Dup1.fasta/Dup2.fasta/2' |sed 's/Dup1/Dup2/3' >blasts25.sh

for f in *25kbDup2.blastout; do sh reformat_blast_coords.sh -i $f -o ${f}.coords;done

#Calculate sum of 25kb borders that match
for f in *25kbDup2.blastout.coords; do less $f |awk 'BEGIN{FS = "\t"; sum=0}{ split($1,qpos, "[:-]"); if(qpos[2]<qpos[3]) {sum += qpos[3]-qpos[2]} else {sum += qpos[2]-qpos[3]} }END{print sum}' ;done

 for f in *25kbDup2.blastout.coords; do les
s $f |awk 'BEGIN{FS = "\t"; sum=0}{ split($2,qpos, "[:-]"); if(qpos[2]<qpos[3]) {sum += qpos[3]-qpos[2]} else {sum += qpos[2]-qpos[3]} }END{print sum}' ;done
```

# Repeat Coverage of Borders

#coverage of 10kb and 25kb regions by repeats in each genome top is dup1 bottom is dup2
awk '{print $4}' DuplicationExtractionSamtools.sh |sed 's/:/\t/g' |sed 's/-/\t/g' >AllCoordinatesBothBorders.bed
bedtools coverage -a AllCoordinatesBothBorders.bed -b AllRepeatsAllSpecies.gff3 |less
Chromosome_06   5345155 5370155 58      13468   25000   0.5387200
Chromosome_06   5360155 5370155 15      6722    10000   0.6722000
Chromosome_06   5580108 5590108 13      2895    10000   0.2895000
Chromosome_06   5580108 5605108 24      5939    25000   0.2375600
Chromosome_06_pilon     45335005        45360005        20      4779    25000   0.1911600
Chromosome_06_pilon     45350005        45360005        7       2756    10000   0.2756000
Chromosome_06_pilon     45559998        45569998        15      7398    10000   0.7398000
Chromosome_06_pilon     45559998        45584998        46      15483   25000   0.6193200
JAIOJX010000025.1       139034834       139059834       50      7811    25000   0.3124400
JAIOJX010000025.1       139049834       139059834       19      3266    10000   0.3266000
JAIOJX010000025.1       139441890       139451890       23      2888    10000   0.2888000
JAIOJX010000025.1       139441890       139466890       46      6786    25000   0.2714400
NC_010450.4     56005000        56030000        64      13103   25000   0.5241200
NC_010450.4     56020000        56030000        29      4635    10000   0.4635000
NC_010450.4     56265000        56275000        15      3898    10000   0.3898000
NC_010450.4     56265000        56290000        30      8470    25000   0.3388000
NC_030813.1     72735000        72760000        36      15445   25000   0.6178000
NC_030813.1     72750000        72760000        15      7544    10000   0.7544000
NC_030813.1     72950000        72960000        10      1729    10000   0.1729000
NC_030813.1     72950000        72975000        18      7766    25000   0.3106400
NC_037333.1     72145967        72170967        42      14651   25000   0.5860400
NC_037333.1     72160967        72170967        11      5964    10000   0.5964000
NC_037333.1     72361730        72371730        7       1600    10000   0.1600000
NC_037333.1     72361730        72386730        15      4934    25000   0.1973600
NC_047038.1     75724265        75749265        47      11271   25000   0.4508400
NC_047038.1     75739265        75749265        15      4195    10000   0.4195000
NC_047038.1     76150403        76160403        14      5250    10000   0.5250000
NC_047038.1     76150403        76175403        26      8903    25000   0.3561200
NC_047044.1     51919744        51944744        37      9946    25000   0.3978400
NC_047044.1     51934744        51944744        16      6296    10000   0.6296000
NC_047044.1     51947847        51957847        18      7790    10000   0.7790000
NC_047044.1     51947847        51972847        36      21955   25000   0.8782000
NC_052179.1     141645000       141670000       68      14002   25000   0.5600800
NC_052179.1     141660000       141670000       27      4807    10000   0.4807000
NC_052179.1     141740000       141750000       13      2694    10000   0.2694000
NC_052179.1     141740000       141765000       30      5081    25000   0.2032400
NC_056059.1     72873373        72898373        48      15073   25000   0.6029200
NC_056059.1     72888373        72898373        18      5729    10000   0.5729000
NC_056059.1     73100292        73110292        12      2215    10000   0.2215000
NC_056059.1     73100292        73125292        22      7915    25000   0.3166000
NC_059163.1     44983537        45008537        22      5710    25000   0.2284000
NC_059163.1     44998537        45008537        9       3585    10000   0.3585000
NC_059163.1     45229734        45239734        26      4557    10000   0.4557000
NC_059163.1     45229734        45254734        70      11671   25000   0.4668400
NC_062553.1     55795891        55820891        57      11013   25000   0.4405200
NC_062553.1     55810891        55820891        21      4103    10000   0.4103000
NC_062553.1     56041056        56051056        21      5105    10000   0.5105000
NC_062553.1     56041056        56066056        34      9012    25000   0.3604800
NC_080188.1     31212944        31237944        37      8133    25000   0.3253200
NC_080188.1     31227944        31237944        10      2063    10000   0.2063000
NC_080188.1     31568314        31578314        6       2520    10000   0.2520000
NC_080188.1     31568314        31593314        24      5667    25000   0.2266800
NC_087436.1     60827525        60852525        22      6912    25000   0.2764800
NC_087436.1     60842525        60852525        13      3345    10000   0.3345000
NC_087436.1     60949024        60959024        9       1253    10000   0.1253000
NC_087436.1     60949024        60974024        22      3480    25000   0.1392000
NC_087436.1     84014263        84039263        22      4951    25000   0.1980400
NC_087436.1     84029263        84039263        10      2283    10000   0.2283000
NC_087436.1     84160199        84170199        11      2857    10000   0.2857000
NC_087436.1     84160199        84185199        29      6250    25000   0.2500000
NC_089270.1     42024609        42049609        35      8697    25000   0.3478800
NC_089270.1     42039609        42049609        21      4592    10000   0.4592000
NC_089270.1     42350604        42360604        16      1616    10000   0.1616000
NC_089270.1     42350604        42375604        48      6236    25000   0.2494400
NC_090827.1     75446912        75471912        28      9742    25000   0.3896800
NC_090827.1     75461912        75471912        10      4358    10000   0.4358000
NC_090827.1     75862669        75872669        15      3231    10000   0.3231000
NC_090827.1     75862669        75887669        41      10034   25000   0.4013600
PVHT020000886.1 30335000        30360000        29      6449    25000   0.2579600
PVHT020000886.1 30350000        30360000        19      3562    10000   0.3562000
PVHT020000886.1 30540000        30550000        11      2860    10000   0.2860000
PVHT020000886.1 30540000        30565000        32      7923    25000   0.3169200
### Repeat Types in each border
```bash
#This is the count of repeat types in every species overlap of 10kb
bedtools intersect -wo -a AllCoordinatesBothBorders.bed -b AllRepeatsAllSpecies.gff3 |sed 's/#/\t/g' |cut -f 13|sort|uniq -c |sort -k1,1nr |less
    580 SINE/tRNA
    494 LINE/L1
    239 LINE/RTE-BovB
     85 LTR/ERVL-MaLR
     79 LTR/ERV1
     77 DNA/hAT-Charlie
     58 LINE/L2
     50 LTR/ERVL
     36 SINE/MIR
     36 Unknown
     29 SINE/tRNA-Core-RTE
     21 DNA/TcMar-Mariner
     18 LINE
     17 DNA/TcMar-Tigger
     10 Simple_repeat
     10 SINE/ID
      5 DNA/hAT-Tip100
      4 DNA/hAT-Blackjack
      2 LINE/CR1
      2 LTR/ERVK
      2 PLE/Chlamys
      1 SINE/5S
```


### Individual repeat type presence in both borders
```bash
LINE/RTE-BovB was present in both borders of all of these species-- to varying degrees
Bison,cattle, bubalis, M. reevesi, O. aries, c. canadensis, T. kanchil, goat
bedtools coverage -a AllCoordinatesBothBorders.bed -b <(grep "LINE/RTE-BovB" AllRepeatsAllSpecies.gff3) |less
Chromosome_06_pilon     45350005        45360005        2       1810    10000   0.1810000
Chromosome_06_pilon     45559998        45569998        6       3339    10000   0.3339000
NC_037333.1     72160967        72170967        2       416     10000   0.0416000
NC_037333.1     72361730        72371730        1       212     10000   0.0212000
NC_059163.1     44998537        45008537        3       1884    10000   0.1884000
NC_059163.1     45229734        45239734        10      2629    10000   0.2629000
NC_087436.1     84029263        84039263        0       0       10000   0.0000000
NC_087436.1     84160199        84170199        0       0       10000   0.0000000
NC_087436.1     60842525        60852525        0       0       10000   0.0000000
NC_087436.1     60949024        60959024        0       0       10000   0.0000000
Chromosome_06   5360155 5370155 4       5251    10000   0.5251000
Chromosome_06   5580108 5590108 1       820     10000   0.0820000
NC_030813.1     72750000        72760000        5       800     10000   0.0800000
NC_030813.1     72950000        72960000        1       338     10000   0.0338000
NC_090827.1     75461912        75471912        0       0       10000   0.0000000
NC_090827.1     75862669        75872669        0       0       10000   0.0000000
NC_080188.1     31227944        31237944        0       0       10000   0.0000000
NC_080188.1     31568314        31578314        0       0       10000   0.0000000
NC_089270.1     42039609        42049609        6       391     10000   0.0391000
NC_089270.1     42350604        42360604        5       575     10000   0.0575000
NC_056059.1     72888373        72898373        6       3481    10000   0.3481000
NC_056059.1     73100292        73110292        2       848     10000   0.0848000
NC_062553.1     55810891        55820891        0       0       10000   0.0000000
NC_062553.1     56041056        56051056        0       0       10000   0.0000000
NC_010450.4     56020000        56030000        0       0       10000   0.0000000
NC_010450.4     56265000        56275000        0       0       10000   0.0000000
JAIOJX010000025.1       139049834       139059834       3       893     10000   0.0893000
JAIOJX010000025.1       139441890       139451890       2       471     10000   0.0471000
NC_047038.1     75739265        75749265        0       0       10000   0.0000000
NC_047038.1     76150403        76160403        0       0       10000   0.0000000
NC_047044.1     51934744        51944744        0       0       10000   0.0000000
NC_047044.1     51947847        51957847        0       0       10000   0.0000000
PVHT020000886.1 30350000        30360000        0       0       10000   0.0000000
PVHT020000886.1 30540000        30550000        0       0       10000   0.0000000
NC_052179.1     141660000       141670000       0       0       10000   0.0000000
NC_052179.1     141740000       141750000       0       0       10000   0.0000000
Chromosome_06_pilon     45335005        45360005        4       2314    25000   0.0925600
Chromosome_06_pilon     45559998        45584998        19      7542    25000   0.3016800
NC_037333.1     72145967        72170967        16      6528    25000   0.2611200
NC_037333.1     72361730        72386730        5       2378    25000   0.0951200
NC_059163.1     44983537        45008537        4       1918    25000   0.0767200
NC_059163.1     45229734        45254734        23      5579    25000   0.2231600
NC_087436.1     84014263        84039263        0       0       25000   0.0000000
NC_087436.1     84160199        84185199        0       0       25000   0.0000000
NC_087436.1     60827525        60852525        0       0       25000   0.0000000
NC_087436.1     60949024        60974024        0       0       25000   0.0000000
Chromosome_06   5345155 5370155 18      8548    25000   0.3419200
Chromosome_06   5580108 5605108 2       1036    25000   0.0414400
NC_030813.1     72735000        72760000        15      7383    25000   0.2953200
NC_030813.1     72950000        72975000        6       5412    25000   0.2164800
NC_090827.1     75446912        75471912        0       0       25000   0.0000000
NC_090827.1     75862669        75887669        0       0       25000   0.0000000
NC_080188.1     31212944        31237944        0       0       25000   0.0000000
NC_080188.1     31568314        31593314        0       0       25000   0.0000000
NC_089270.1     42024609        42049609        11      3466    25000   0.1386400
NC_089270.1     42350604        42375604        19      3515    25000   0.1406000
NC_056059.1     72873373        72898373        17      10644   25000   0.4257600
NC_056059.1     73100292        73125292        8       5469    25000   0.2187600
NC_062553.1     55795891        55820891        0       0       25000   0.0000000
NC_062553.1     56041056        56066056        0       0       25000   0.0000000
NC_010450.4     56005000        56030000        0       0       25000   0.0000000
NC_010450.4     56265000        56290000        0       0       25000   0.0000000
JAIOJX010000025.1       139034834       139059834       8       1671    25000   0.0668400
JAIOJX010000025.1       139441890       139466890       5       671     25000   0.0268400
NC_047038.1     75724265        75749265        0       0       25000   0.0000000
NC_047038.1     76150403        76175403        0       0       25000   0.0000000
NC_047044.1     51919744        51944744        0       0       25000   0.0000000
NC_047044.1     51947847        51972847        0       0       25000   0.0000000
PVHT020000886.1 30335000        30360000        0       0       25000   0.0000000
PVHT020000886.1 30540000        30565000        0       0       25000   0.0000000
NC_052179.1     141645000       141670000       0       0       25000   0.0000000
NC_052179.1     141740000       141765000       0       0       25000   0.0000000

LINE/L1 coverage in all borders from all species
bedtools coverage -a AllCoordinatesBothBorders.bed -b <(grep "LINE/L1" AllRepeatsAllSpecies.gff3) |less                                                                                          
Chromosome_06_pilon     45350005        45360005        2       462     10000   0.0462000
Chromosome_06_pilon     45559998        45569998        6       3670    10000   0.3670000
NC_037333.1     72160967        72170967        7       5073    10000   0.5073000
NC_037333.1     72361730        72371730        3       659     10000   0.0659000
NC_059163.1     44998537        45008537        2       1045    10000   0.1045000
NC_059163.1     45229734        45239734        1       284     10000   0.0284000
NC_087436.1     84029263        84039263        0       0       10000   0.0000000
NC_087436.1     84160199        84170199        2       1461    10000   0.1461000
NC_087436.1     60842525        60852525        3       1275    10000   0.1275000
NC_087436.1     60949024        60959024        4       466     10000   0.0466000
Chromosome_06   5360155 5370155 6       648     10000   0.0648000
Chromosome_06   5580108 5590108 6       1434    10000   0.1434000
NC_030813.1     72750000        72760000        8       6311    10000   0.6311000
NC_030813.1     72950000        72960000        4       891     10000   0.0891000
NC_090827.1     75461912        75471912        4       3378    10000   0.3378000
NC_090827.1     75862669        75872669        3       1195    10000   0.1195000
NC_080188.1     31227944        31237944        2       692     10000   0.0692000
NC_080188.1     31568314        31578314        4       2125    10000   0.2125000
NC_089270.1     42039609        42049609        8       3684    10000   0.3684000
NC_089270.1     42350604        42360604        2       214     10000   0.0214000
NC_056059.1     72888373        72898373        4       884     10000   0.0884000
NC_056059.1     73100292        73110292        4       750     10000   0.0750000
NC_062553.1     55810891        55820891        5       815     10000   0.0815000
NC_062553.1     56041056        56051056        7       1543    10000   0.1543000
NC_010450.4     56020000        56030000        4       677     10000   0.0677000
NC_010450.4     56265000        56275000        4       1337    10000   0.1337000
JAIOJX010000025.1       139049834       139059834       4       561     10000   0.0561000
JAIOJX010000025.1       139441890       139451890       2       250     10000   0.0250000
NC_047038.1     75739265        75749265        7       2847    10000   0.2847000
NC_047038.1     76150403        76160403        5       3564    10000   0.3564000
NC_047044.1     51934744        51944744        10      4674    10000   0.4674000
NC_047044.1     51947847        51957847        13      6710    10000   0.6710000
PVHT020000886.1 30350000        30360000        6       1022    10000   0.1022000
PVHT020000886.1 30540000        30550000        2       817     10000   0.0817000
NC_052179.1     141660000       141670000       6       1256    10000   0.1256000
NC_052179.1     141740000       141750000       5       1447    10000   0.1447000
Chromosome_06_pilon     45335005        45360005        5       1057    25000   0.0422800
Chromosome_06_pilon     45559998        45584998        8       5051    25000   0.2020400
NC_037333.1     72145967        72170967        9       5346    25000   0.2138400
NC_037333.1     72361730        72386730        4       1347    25000   0.0538800
NC_059163.1     44983537        45008537        6       1902    25000   0.0760800
NC_059163.1     45229734        45254734        6       1046    25000   0.0418400
NC_087436.1     84014263        84039263        5       1465    25000   0.0586000
NC_087436.1     84160199        84185199        5       2797    25000   0.1118800
NC_087436.1     60827525        60852525        8       4303    25000   0.1721200
NC_087436.1     60949024        60974024        11      1807    25000   0.0722800
Chromosome_06   5345155 5370155 12      1531    25000   0.0612400
Chromosome_06   5580108 5605108 10      2470    25000   0.0988000
NC_030813.1     72735000        72760000        11      6561    25000   0.2624400
NC_030813.1     72950000        72975000        5       1566    25000   0.0626400
NC_090827.1     75446912        75471912        10      6413    25000   0.2565200
NC_090827.1     75862669        75887669        11      4392    25000   0.1756800
NC_080188.1     31212944        31237944        12      3881    25000   0.1552400
NC_080188.1     31568314        31593314        8       3214    25000   0.1285600
NC_089270.1     42024609        42049609        8       3825    25000   0.1530000
NC_089270.1     42350604        42375604        6       712     25000   0.0284800
NC_056059.1     72873373        72898373        5       1185    25000   0.0474000
NC_056059.1     73100292        73125292        6       1670    25000   0.0668000
NC_062553.1     55795891        55820891        11      1767    25000   0.0706800
NC_062553.1     56041056        56066056        9       1988    25000   0.0795200
NC_010450.4     56005000        56030000        14      4011    25000   0.1604400
NC_010450.4     56265000        56290000        6       2128    25000   0.0851200
JAIOJX010000025.1       139034834       139059834       8       1734    25000   0.0693600
JAIOJX010000025.1       139441890       139466890       5       1137    25000   0.0454800
NC_047038.1     75724265        75749265        16      5383    25000   0.2153200
NC_047038.1     76150403        76175403        10      6386    25000   0.2554400
NC_047044.1     51919744        51944744        12      5130    25000   0.2052000
NC_047044.1     51947847        51972847        22      17929   25000   0.7171600
PVHT020000886.1 30335000        30360000        6       1022    25000   0.0408800
PVHT020000886.1 30540000        30565000        8       2470    25000   0.0988000
NC_052179.1     141645000       141670000       20      5829    25000   0.2331600
NC_052179.1     141740000       141765000       11      2278    25000   0.0911200

SINE/tRNA
bedtools coverage -a AllCoordinatesBothBorders.bed -b <(grep "SINE/tRNA" AllRepeatsAllSpecies.gff3) |less                                                                                           
Chromosome_06_pilon     45350005        45360005        3       484     10000   0.0484000
Chromosome_06_pilon     45559998        45569998        3       394     10000   0.0394000
NC_037333.1     72160967        72170967        2       478     10000   0.0478000
NC_037333.1     72361730        72371730        2       308     10000   0.0308000
NC_059163.1     44998537        45008537        2       263     10000   0.0263000
NC_059163.1     45229734        45239734        8       911     10000   0.0911000
NC_087436.1     84029263        84039263        0       0       10000   0.0000000
NC_087436.1     84160199        84170199        0       0       10000   0.0000000
NC_087436.1     60842525        60852525        0       0       10000   0.0000000
NC_087436.1     60949024        60959024        0       0       10000   0.0000000
Chromosome_06   5360155 5370155 2       362     10000   0.0362000
Chromosome_06   5580108 5590108 3       298     10000   0.0298000
NC_030813.1     72750000        72760000        2       486     10000   0.0486000
NC_030813.1     72950000        72960000        4       495     10000   0.0495000
NC_090827.1     75461912        75471912        2       692     10000   0.0692000
NC_090827.1     75862669        75872669        2       288     10000   0.0288000
NC_080188.1     31227944        31237944        4       860     10000   0.0860000
NC_080188.1     31568314        31578314        1       120     10000   0.0120000
NC_089270.1     42039609        42049609        4       641     10000   0.0641000
NC_089270.1     42350604        42360604        2       318     10000   0.0318000
NC_056059.1     72888373        72898373        4       394     10000   0.0394000
NC_056059.1     73100292        73110292        5       489     10000   0.0489000
NC_062553.1     55810891        55820891        13      2563    10000   0.2563000
NC_062553.1     56041056        56051056        14      3565    10000   0.3565000
NC_010450.4     56020000        56030000        18      3268    10000   0.3268000
NC_010450.4     56265000        56275000        11      2566    10000   0.2566000
JAIOJX010000025.1       139049834       139059834       4       1000    10000   0.1000000
JAIOJX010000025.1       139441890       139451890       11      1593    10000   0.1593000
NC_047038.1     75739265        75749265        4       618     10000   0.0618000
NC_047038.1     76150403        76160403        5       1088    10000   0.1088000
NC_047044.1     51934744        51944744        4       1221    10000   0.1221000
NC_047044.1     51947847        51957847        3       785     10000   0.0785000
PVHT020000886.1 30350000        30360000        11      2361    10000   0.2361000
PVHT020000886.1 30540000        30550000        7       1676    10000   0.1676000
NC_052179.1     141660000       141670000       13      3114    10000   0.3114000
NC_052179.1     141740000       141750000       5       1116    10000   0.1116000
Chromosome_06_pilon     45335005        45360005        7       915     25000   0.0366000
Chromosome_06_pilon     45559998        45584998        8       1263    25000   0.0505200
NC_037333.1     72145967        72170967        9       1232    25000   0.0492800
NC_037333.1     72361730        72386730        2       308     25000   0.0123200
NC_059163.1     44983537        45008537        7       1105    25000   0.0442000
NC_059163.1     45229734        45254734        18      2322    25000   0.0928800
NC_087436.1     84014263        84039263        0       0       25000   0.0000000
NC_087436.1     84160199        84185199        0       0       25000   0.0000000
NC_087436.1     60827525        60852525        0       0       25000   0.0000000
NC_087436.1     60949024        60974024        0       0       25000   0.0000000
Chromosome_06   5345155 5370155 14      2262    25000   0.0904800
Chromosome_06   5580108 5605108 6       640     25000   0.0256000
NC_030813.1     72735000        72760000        7       1502    25000   0.0600800
NC_030813.1     72950000        72975000        5       610     25000   0.0244000
NC_090827.1     75446912        75471912        7       1819    25000   0.0727600
NC_090827.1     75862669        75887669        12      2182    25000   0.0872800
NC_080188.1     31212944        31237944        11      2453    25000   0.0981200
NC_080188.1     31568314        31593314        7       1312    25000   0.0524800
NC_089270.1     42024609        42049609        8       1203    25000   0.0481200
NC_089270.1     42350604        42375604        7       946     25000   0.0378400
NC_056059.1     72873373        72898373        16      1838    25000   0.0735200
NC_056059.1     73100292        73125292        6       585     25000   0.0234000
NC_062553.1     55795891        55820891        39      8120    25000   0.3248000
NC_062553.1     56041056        56066056        23      5902    25000   0.2360800
NC_010450.4     56005000        56030000        36      7086    25000   0.2834400
NC_010450.4     56265000        56290000        22      5180    25000   0.2072000
JAIOJX010000025.1       139034834       139059834       17      3407    25000   0.1362800
JAIOJX010000025.1       139441890       139466890       25      3963    25000   0.1585200
NC_047038.1     75724265        75749265        19      3436    25000   0.1374400
NC_047038.1     76150403        76175403        7       1440    25000   0.0576000
NC_047044.1     51919744        51944744        12      3113    25000   0.1245200
NC_047044.1     51947847        51972847        6       1648    25000   0.0659200
PVHT020000886.1 30335000        30360000        19      4153    25000   0.1661200
PVHT020000886.1 30540000        30565000        19      4135    25000   0.1654000
NC_052179.1     141645000       141670000       23      5828    25000   0.2331200
NC_052179.1     141740000       141765000       7       1654    25000   0.0661600
```

### Attempt to overlap the matching regions from each duplicate to repeats: How many have the same type of repeat in the matching sequences between borders?  Proportion?

So this got the gave the counts of each repeat type overlap with a match between borders. Modify the cut to get border 2 and change the repeat type to all three types.
```bash
ls -1 *coords |while read line; do cat $line |cut -f 1 |sed 's/:/\t/g' |sed 's/-/\t/g' |sort -k1,1V -k2,3 |bedtools merge -i - |bedtools coverage -a - -b  <( grep "LINE/RTE-BovB" AllRepeatsAllSpecies.gff3)  |awk '{len[$1] += ($5 - $4)} END {for (chr in len) print chr, len[chr]}' ;done |less
```
But the finer picture of matching fragments against repeats is Bison, sheep and water buffalo have matching fragments at both ends of the duplication that are also a LINE/RTE-BovB, Dolphin, Donkey, Warthog, and grey whale have matching fragments at both ends of the duplication that are also a LINE/L1, and pig, donkey, warthog, hippo, catwag (peccary) have matching fragments at both ends of the duplication that are also a SINE/tRNA.

The phylogeny places hippo close to grey whale and dolphin, but the repeats keep it more similar to the pig clade





