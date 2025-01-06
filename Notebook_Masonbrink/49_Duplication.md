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
##### NCBI Taxonomy Species Phylogeny
![NCBI Taxonomy Species Phylogeny](./Assets/DuplicationPhylogeny.png)

##### BUSCO Species Phylogeny 
![BUSCO Species Phylogeny](./Assets/SharuPhylogeny.png)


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



### Minimap Sequential to get synteny plots -- This did help me refine coordinates of duplication, but would not work with the synteny app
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



# This file is too huge to be able to upload to the interactive graphing app.  Create one here
```
/work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation

ls -lrth AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf
-rw-rwxr--. 1 remkv6 its-hpc-nova-gif 2.8G Oct 22 14:45 AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf

#reduce it to only the region of chr 6 of interest with a 4kb buffer and removing self hits
less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="Chromosome_06_pilon" && $3>45396000 && $4<45604001 && $6!=$1' |wc
   2216   35456  298371
]less AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf |awk '$1=="Chromosome_06_pilon" && $3>45396000 && $4<45604001 && $6!=$1' >JustBisonRegion.paf

ls -lrth JustBisonRegion.paf
-rw-r--r--. 1 remkv6 its-hpc-nova-gif 292K Dec 10 12:36 JustBisonRegion.paf
```

I need the format to be like this to get into interactive graphing
```
chromosome"\t"chr_length"\t"chr_start"\t"chr_end"\t"subject_chromosome"\t"chr_length"\t"subject_chr_start"\t"subject_chr_end"\t"strand"\t"(repeat the same pattern from 5th column for new subject)
```

##### distribution of the hits to the region of interest from JustBisonRegion.paf
```
less JustBisonRegion.paf |awk '{print $6}' |sort |uniq -c |less
    150 JAIOJX010000025.1
    501 NC_037333.1
     21 NC_052179.1
    483 NC_056059.1
    426 NC_059163.1
     38 NC_062553.1
    166 NC_080188.1
     45 NC_087436.1
    178 NC_089270.1
    193 NC_090827.1
     15 PVHT020000886.1
```
## Following the same order as the phylogeny to ensure the synteny is really there, bottom up. 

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


### Grab the coordinates that intersect with these in the paf file
```
# create the format that is needed for graphing app

#this allows the bedtools intersect to see both the query and subject, as they were not always both present. 
 awk -F"\t" '{print $1"\t"$3"\t"$4"\t"$1"#"$2"#"$3"#"$4"#"$5"#"$6"#"$7"#"$8"#"$9"#"$10"#"$11"#"$12"#"$13"#"$14"#"$15"#"$16}' AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf >ReformattedAllSingleChromosomesCombinedPaf.bed
 
awk -F"\t" '{print $6"\t"$8"\t"$9"\t"$1"#"$2"#"$3"#"$4"#"$5"#"$6"#"$7"#"$8"#"$9"#"$10"#"$11"#"$12"#"$13"#"$14"#"$15"#"$16}' AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf >>ReformattedAllSingleChromosomesCombinedPaf.bed
  
  
  awk -F"\t" '{print $6"\t"$8"\t"$9"\t"$2"#"$1"#"$2"#"$3"#"$4"#"$5}' AllSingleChromosomesCombined_AllSingleChromosomesCombined_minimap2.paf >>ReformattedAllSingleChromosomesCombinedPaf.bed

# get the intersects which should be all of the homologous regions along this duplication
bedtools intersect -wo -a CoordinatesToKeep.bed -b ReformattedAllSingleChromosomesCombinedPaf.bed >test

#get it in the right order for synteny
less test |cut -f 4,5,6,7 |sed 's/#/\t/g' |awk '$1!=$5' |awk '{print $1,$4,$2,$3,$5,$8,$6,$7,$9}' |tr " " "\t" >16SpeciesSynteny.tab

These are coordinates that I could convert into another type of visualization, but will not work for interactive graphing
```









## This was the initial attempt where I used seqeuntial minimaps to make the synteny.  This will not create the synteny file needed for interactive graphing. 

##### Bison to TragulusKanchilUnknown
This was my first attempt at this, but it came out very clear
```
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="JAIOJX010000025.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '{print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 50000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

Chromosome_06_pilon 45396000 - 5604001
JAIOJX010000025.1       139070784       139441988 371204
```



##### Bison to NC_056059.1 (ovis aries )
```
Very clear cutoff here, nothing else reasonably close to 219kb
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_056059.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>100 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less


NC_056059.1     72826130        72837377 11247
NC_056059.1     72876614        73096567 219953

```

##### Bison to NC_059163.1 bubalis bubalis chromsome 7
```
Very clear cutoff again, nothing else reasonable close to 223kb
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_059163.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>100 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_059163.1     45016382        45239535 223153
NC_059163.1     45271660        45282712 11052
```

##### Bison to NC_062553.1 Phacochoerus africanus chromosome 10
This must be more distant, as I can only find 54kb of homology. perhaps I need to loosen the parameters as in the first 
```
 less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_062553.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>100 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 50000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_062553.1     55768297        55858327 90030
NC_062553.1     55922476        56039769 117293
```

##### Bison to NC_080188.1 Hippopotamus amphibius chromosome 3
```
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_080188.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>500 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less


NC_080188.1     31248328        31253825 5497
NC_080188.1     31285954        31348865 62911
NC_080188.1     31362595        31379041 16446
NC_080188.1     31394514        31452821 58307
NC_080188.1     31481868        31493918 12050
NC_080188.1     31503932        31558648 54716
```

##### Bison to NC_087436.1 Camelus dromedarius chromosome 1

This one is supposed to be a duplication of one of these genes at ~14mb apart. very clear two regions.  
```
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_087436.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>500 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_087436.1     60868067        60935274 67207
NC_087436.1     60949346        60961691 12345
NC_087436.1     84039156        84047619 8463
NC_087436.1     84063637        84106345 42708
NC_087436.1     84129185        84137264 8079
```

##### Bison to NC_089270.1 aka Muntiacus reevesi chromosome 22
very clear cutoff here
```
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_089270.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>500 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_089270.1     42098443        42147434 48991
NC_089270.1     42165969        42307625 141656
NC_089270.1     42347280        42355491 8211
```

##### Bison to NC_090827.1 aka Eschrichtius robustus chromosome 4
No other entries here besideds these, perfect sized. 
```
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="NC_090827.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>500 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 10000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less

NC_090827.1     75510901        75589456 78555
NC_090827.1     75628005        75664720 36715
NC_090827.1     75676029        75692386 16357
NC_090827.1     75703639        75784724 81085
NC_090827.1     75838938        75849616 10678
```

##### Bison to PVHT020000886.1 CatagonusWagneriUnknown
I really had to loosen parameters to get the region of this duplication, this must be a very distant species.  See above shows that they only have one of the four genes. 
```
less JustBisonRegion.paf |sort -k6,6V -k8,9n |awk -F"\t" '$6=="PVHT020000886.1" ' |awk '{print $1,$2,$3,$4,$6,$7,$8,$9,$5}' |awk '($8-$7)>100 {print $5,$7,$8}' |tr " " "\t" |bedtools merge -d 50000 -i - |awk ' ($3-$2)>5000 {print $0,$3-$2}' |less                     

PVHT020000886.1 30456362        30500610 44248
```


# Retry producing a synteny file that can be used with Alex's python script for synteny
The last attempt did not have all of the single chromosomes from every species included and the query needs to be the same for each. 

##### Get the query and subject correct.
```
#get all chromosomes together
cat BisonChromChromosome_06_pilon.fasta BosTaurusChromosome6NC_037333.fasta BubalisBubalisChromosome7NC_059163.fasta CamelusDromedariusChromosome1NC_087436.fasta CapraHircusChromosome6CP168616.fasta CatagonusWagneriUnknownPVHT020000886.fasta CervusCanadensisChromosome_06.fasta EquusAsinusChromosome3NC_052179.fasta EschrichtiusRobustusChromosome4NC_090827.fasta HippopotamusAmphibiusChromosome3NC_080188.fasta MuntiacusReevesiChromosome22NC_089270.fasta OvisAriesChromosome6NC_056059.fasta PhacochoerusAfricanusChromosome10NC_062553.fasta SusScrofaChromosome8CP071559.fasta TragulusKanchilUnknownJAIOJX010000025.fasta TursiopsTruncatusChromosonme4and11.fasta >AllSingleChromosomesCombined.fasta

# what is the expected number of scaffolds/contigs?
 grep -c ">" *fasta
BisonChromChromosome_06_pilon.fasta:1
BosTaurusChromosome6NC_037333.fasta:1
BubalisBubalisChromosome7NC_059163.fasta:1
CamelusDromedariusChromosome1NC_087436.fasta:1
CapraHircusChromosome6CP168616.fasta:1
CatagonusWagneriUnknownPVHT020000886.fasta:1
CervusCanadensisChromosome_06.fasta:1
EquusAsinusChromosome3NC_052179.fasta:1
EschrichtiusRobustusChromosome4NC_090827.fasta:1
HippopotamusAmphibiusChromosome3NC_080188.fasta:1
MuntiacusReevesiChromosome22NC_089270.fasta:1
OvisAriesChromosome6NC_056059.fasta:1
PhacochoerusAfricanusChromosome10NC_062553.fasta:1
SusScrofaChromosome8CP071559.fasta:1
TragulusKanchilUnknownJAIOJX010000025.fasta:1
TursiopsTruncatusChromosonme4and11.fasta:2

#total is 17 expected

# Did we get the expected number? Yes. 
 grep -c ">" AllSingleChromosomesCombined.fasta
17
```

##### Run minimap with Bison query
```
echo "sh runMinimap.sh BisonChromChromosome_06_pilon.fasta AllSingleChromosomesCombined.fasta" >BisonChr6ToAllSingleChromosomes.sh
```
Results
```
ls -lrth BisonChromChromosome_06_pilon_AllSingleChromosomesCombined_minimap2.fasta
-rw-r--r--. 1 remkv6 its-hpc-nova-gif 175M Dec 17 12:55 BisonChromChromosome_06_pilon_AllSingleChromosomesCombined_minimap2.paf

Count of hits on subject
cut -f 6 BisonChromChromosome_06_pilon_AllSingleChromosomesCombined_minimap2.paf |sort |uniq -c |less
```
| Count | Contig_name | Species and Chromosome |
|--------|---------------------|-------------------------------------|
| 378224 | Chromosome_06_pilon |  BisonChr6 |
|  56796 | JAIOJX010000025.1 | TragulusKanchilUnknownJAIOJX010000025 |
| 275544 | NC_037333.1 | BosTaurusChromosome6NC_037333 |
|  27071 | NC_047038.1 | TursiopsTruncatusChromosome_04 |
|   5878 | NC_047044.1 | TursiopsTruncatusChromosome_11 |
|  13911 | NC_052179.1 | EquusAsinusChromosome3NC_052179 |
| 186119 | NC_056059.1 | OvisAriesChromosome6NC_056059 |
| 246323 | NC_059163.1 | BubalisBubalisChromosome7NC_059163 |
|  13553 | NC_062553.1 | PhaocochoerusAfricanusChromosome10 |
|  22888 | NC_080188.1 | HippopotamusAmphibiusChromosome3NC_080188 |
|  15832 | NC_087436.1 | CamelusDromedariusChromosome1NC_087436 |
|  55774 | NC_089270.1 | MuntiacusReevesiChromosome22NC_089270 |
|  29379 | NC_090827.1 | EschrichtiusRobustusChromosome4NC_090827 |
|   4339 | PVHT020000886.1 | CatagonusWagneriUnknownPVHT020000886 |


This only got 14 of the 17 possible hits. who is missing? 
```

|------------------|
|Capra hircus | 6CP168616 |
|Sus scrofa | CP071559 |
|Cervus canadensis  |Chromosome_06 |
```

Run minimap with a reversed qeury and subject
```
echo "sh runMinimap.sh  AllSingleChromosomesCombined.fasta BisonChromChromosome_06_pilon.fasta" >BisonChr6ToAllSingleChromosomes.sh
```

Results
```
less AllSingleChromosomesCombined_BisonChromChromosome_06_pilon_minimap2.paf |awk '$1!=$6 && $6=="Chromosome_06_pilon" && $8>45380000 && $9<45620001 ' |cut -f 1 |sort|uniq -c |less
```
| Count|     Query|
|------|--------------|
| 1305 | Chromosome_06 |
| 799 | CP071559.1 |
| 3594 | CP168616.1 |

```
# grabs 14 species
 less AllSingleChromosomesCombined_BisonChromChromosome_06_pilon_minimap2.paf |awk '$1!=$6 && $6=="Chromosome_06_pilon" && $8>45380000 && $9<45620001 '  |awk -F"\t" 'BEGIN {OFS="\t"} {print $6,$7,$8,$9,$5,$1,$2,$3,$4,$10,$11,$12,$13,$14,$15,$16}' >ReverseMinimap.paf
# grabs remaining 3 and reverses coordinates
```
 less BisonChromChromosome_06_pilon_AllSingleChromosomesCombined_minimap2.paf  |awk '$1!=$6 && $1=="Chromosome_06_pilon" && $3>45380000 && $4<45620001 ' |awk -F"\t" 'BEGIN {OFS="\t"} {print $0}' |cat - ReverseMinimap.paf >16SpeciesSynteny.paf
```

Getting error because the names are being split by periods, and my names do not have periods. fix
```
sed -e 's/Chromosome_06_pilon/Chromosome_06_pilon.1/g' -e 's/Chromosome_06\t/Chromosome_06.1\t/g' 16SpeciesSynteny.paf >DotAdded16SpeciesSynteny.paf
```
```
#  Restarting synteny using Jbrowse 2 to see gene variation as well. 
```
This is working. I need sequential synteny for each species along the tree.  I need to rename the genome threader alignments to represent the correct gene names. It also would not hurt to filter out the very small alignments in paf file for some comparisons.
It also might be better to have the native genes present for better comparison.  Other tracks that might be useful could be repeats, as this is a duplication. 
```
Order of Species
```
Equus
TragulusKanchilUnknownJAIOJX010000025 
Cattle
Bison
Elk
Reeves muntjac
warthog
sus scrofa
Hippopotamus
Catagonus wagneri

Redo mapping of this

camel
whale
Tursiops
capra hircus
ovis aries
Bubalis
```