### Duplication research from Sharu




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




### Identify chromosomes that have these genes and extract the intervening intergenic region with genes. 
```
for f in *fa *fna *fasta; do echo "mkdir "$f"dir; cd "$f"dir; ln -s ../DuplicatedProteins.fasta; ln -s ../"$f" ; ml miniconda3; source activate genomethreader;gth -genomic "$f"  -protein DuplicatedProteins.fasta -gff3out -o "${f%.*}".aln -force -skipalignmentout";done  >gth.sh


Protein sequences of genes within Bison's duplication 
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


```

![Species Phylogeny](./Assets/DuplicationPhylogeny.png)

* CleanGCF_016077325.2_ASM1607732v2_genomic.aln   2 -- 5159 and 5157 are the same gene; 5159/5157,5156
* GCA_022376925.1_ASM2237692v1_genomic.aln        3 -- 5157, and 5159 are the same gene, 5158 and 5159 are the same gene; 5158,5159/5157,5158/5156
* CleanGCF_011762595.1_mTurTru1.mat.Y_genomic.aln 3 -- 5157 and 5159 are the same gene and are duplicated on to another chromosome; 5159/5157, 5156 and then 5159/5157 as the same gene on another chromosome
* CleanGCF_028021215.1_mEscRob2.pri_genomic.aln   2 --  5159 and 5157 are the same gene; 5156,5159/5157
* GCF_036321535.1_mCamDro1.pat_genomic.aln        3 -- 5159/5157, 5156, 5159/5157 -- 14mb apart between the last two genes
* CleanGCA_004024745.2_CatWag_v2_BIUU_UCD_genomic.aln     1 -- Bisbis_mRNA5157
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

