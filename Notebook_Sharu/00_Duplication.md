
```bash
## Get fasta file from Rick
`Chr6Duplicate4Blast.fasta` ~300kb

Use online blastn - megablast
Blast limits reached with standard options. 
Cut short the sequence.
Try core_nt database

REST duplications
https://academic.oup.com/nar/article/34/14/3862/3091629

Use online blastn - megablast, even-toed ungulates and whales

```


Use Protein sequences from the 4 genes instead. 2 full, 2 truncated duplicates.
```bash
>Bisbis_mRNA5156
MTALWNSWPVPAVLRSSGATVRVRKGGSALLPTPAFLMLPARLARRLLCGFLRGPTPIVTRNGVRETLLERRCATDYSSRHSAGLGRGLPRGATATGGNPGGADLEESFLFPEYVLDSESEATLQDQLRELQQRQEEEERRIEQQREERRQQKLGAGRRVHQVVGHPDPTVPPSGQNCSGCGAELHCQDPGVPGYLPSEKFNSAVAEEGGLERTVCQRCWLLVHHRRALRLQVSQGQFLELVSAALRRPEPALVLYMVDLLDLPDTLLPHLPALVGPKQLIVLGNKVDLLPQDTLNYRQRLRERLWDECIGAGLLPPRGYRRAQRSSGDRPRGGEDNANLPSKSSTVLRDVRLISAKTGYGVEELISALQRSWRYRGDVYLVGSTNAGKSTLFNTLLESDYCIAKGAEAIDRATISPWPGTTLNLLKFPICNPTPYRMFQRQKRLKRDATEAEEDLSQQEQNKLNLLKKHGYLVGRVGRTFSYSEAQKDKAAFEFDADSFAFDMGNEPVLAADKSTKRVELTPEDVKDAHWFYDTPGITKENCILSLLTEKEVNIVLPTHSIIPRTFMLKPGMVLFLGALGRIDFLKGNQSAWFTVVASNFLPVHITSLDKADTMYQKHAGHTLLKVPVGGEERMAGFPPLVAEDITLDEGLGESEAVADIKFSSAGWVAVTPQFKDTLTLRGYTPQGTVLTVRRPLLPHIVNIKGKRIKGSVAYKTKRPPALMYNLQKKR.
>Bisbis_mRNA5157 rest
MGMALPNDMYDLPDLSRAELAAPQLIMLANVALTGEVNGGCCDYLVGEERQMAELMPVGDSNFSDSDGEGLEESPEVKGEPSGLENMELESLELNVVQPRPVFEVAAASETYSSNKDVPQETPVAEDKCKNLKTKPFRCKPCQYEAESEEQFVHHIRVHSAKKFFVEESAEKQAKARESGSSTGEEGDFSKGPIRCDRCGYNTNRYDHYTAHLKHHTRAGDNERVYKCIICTYTTTEKNNYVQHVRTHTGERPYKCELCPYSSSQKTHLTRHMRTHSGEKPFKCDQCSYVASNQHEVTRHARQVHNGPKPLNCPHCDYKTADRTSKKCNLQYHFKSKHPTCPNKTMDVSKVKLKKTKKREADLPDNKLTSEKPETEQTKGKGGCDWEEKMRGL.
>Bisbis_mRNA5158 noa
MSDCGMAIGAGLLPPRGYRRPQHLSGHRPPDGEENENVQSKIRTVLRAVRLISAKTGYGVEELISALQRSWRYRGDVYLVGATYAGKPVSLVYSCGFQLSSCFVGKGGYYISEEAHGLYATEGNFTPSTFQKGNNVAFLMFWASLVAQTVKKLPSVWETWVHPWFRKIPWRRNYQPTPVFLPGESHGQRSLVGYSLHGLKELDTTERLTHTH.
>Bisbis_mRNA5159
MKDIYLSVKERRRGPSPLLAQKGRAQIMATQVMGQSSGGGGLFTGSGTMGMALPNDMYDLPDLSRAELAAPQLIMLANVALTGEVNGSCCDYLVGEERQMAELMPVGDSNFSDSDGEGLEESPEVKGEPSGLENMELESLELNVVQPRPVFEVAAASETYSSNKDVPQETPVAEDKCKNLKTKPFRCKPCQYEAESEEQFVHHIRVHSAKKFFVEESAEKQAKARESGSSTGEEGDFSKGPIRCDRCGYNTNRYDHYTAHLKHHTRAGDNERVYKCIICTYTTVSEYHWRKHLRNHFPRKVYTCGKCNYFSDRKNNYVQHVRTHTGERPYKCELCPYSSSQKTHLTRHMRTHSGEKPFKCDQCSYVASNQHEVTRHARQVHNGPKPLNCPHCDYKTADRSNFKKHVELHVNPRQFNCPVCDYAASKKCNLQYHFKSKHPTCPNKTMDVSKVKLKKTKKREADLPDNKLTSEKPETEQTKGKGDVTGKKNERSVKAEKKDNVSKEKKPCSNASSQVTTRTRKSAMEGQEVDASPGNCSEKSCKSKKSKRKVEAEARPLQEPVNDEEPVTKKKRKAESKSKNSQEVPKGDSKVEENKKQNICVKNSTKKKTVRSKSCKKSIQPAQRRPTQMESAQVGCVQTEPLPPPSPPPPPPVGCGEVEVVQKGPVPMEPSPPMEPSPPMEPVEVTPVEMEPSPPLPPPPPEPAQVGSVQVEPPPPPPPLVGDAEIEVVQKGPVETEPPPPMEPIPRRSPRKDNRKEKSSMLSEMARKEQVLIEVGLVPVKDKQLLKESASAQDLFPPSPPLPKESLKGEESKDQNLFPAGEGNEEAPLQKVEAEEAGKSLAGVAAVIKESANTSSSEENLNMPEGETSEDKHQAEAMLCEMEMDTDEKKAENFPSRDSAVEEPVSPPLPALPLEKHEAVSTTAVASPPVTVAVNESQEMDEDEGIHSHDGSDLSDNTSEDSDDSGLNGARPVPQETSGKDGKDALAVKVAEGDFVCIFCDRSFRKEKDYSKHLNRHLVNVYFLEKAAQGQE.
```



## Check if genes are duplicated in different species

```bash
The Bisbis_mRNA5158 sequence matches partially with a long list but with 3 species it has 99% query coverage. Most others have around 55% coverage.

Bos indicus (Bos taurus indicus)  (Zebu/humped cattle)

Cervus elaphus (red deer)
noa:                NC_057820.1:43,141,764 - 43,149,585 - pseudo
noa:                NC_057820.1:43,009,773 - 43,022,491
rest: LOC122696558: NC_057820.1:43,158,640 - 43,187,467
rest: LOC122696555: NC_057820.1:43,030,931 - 43,059,042

Cervus canadensis  (Elk)


Taxonomy
Artiodactyla (even-toed ungulates & whales)   

Bisbis_mRNA5156 NOA hits outside Artiodactyla
.Galeopterus variegatus	placentals	973	1	Galeopterus variegatus hits
...Ictidomys tridecemlineatus	rodents	962	1	Ictidomys tridecemlineatus hits
...Gorilla gorilla gorilla	primates	961	1	Gorilla gorilla gorilla hits
...Marmota marmota marmota	rodents	958	1	Marmota marmota marmota hits
..Trichechus manatus latirostris	placentals

Bisbis_mRNA5158
..Lemur catta	primates	115	1	Lemur catta hits
..Propithecus coquereli	primates	112	1	Propithecus coquereli hits
..Urocitellus parryii	rodents	112	3	Urocitellus parryii hits
.Trichechus manatus latirostris	placentals


Looking at the matches to the truncated proteins, all top matches likely to have the duplication.
Balaenoptera acutorostrata (minke whale) - has the duplication!
LOC103008872  NC_080068.1:66,196,234 - 66,248,025
LOC103007708  NC_080068.1:66,411,430 - 66,442,159
LOC103005565  NC_080068.1:66,177,309 - 66,191,757
LOC103008002 pseudo - 66,388,393..66,395,664

Check more distant organisms
Primates:
Lemur catta	
NOA1: NC_059146.1:7,025,307 - 7,035,402
REST: NC_059146.1:6,990,257 - 7,017,387

Gorilla gorilla gorilla	
NOA1: NC_073227.2:69,343,093 - 69,361,461
REST: NC_073227.2:69,384,659 - 69,418,122

Probably no duplication.

Check closer species, in Laurasiatheria (superorder, placentals)
Pteropus alecto	(bats)
NOA1: NW_006442508.1:11,276,221 - 11,288,628
REST: NW_006442508.1:11,243,211 - 11,266,120

Equus caballus	(odd-toed ungulates)
NOA1: NC_009146.3:77,727,146 - 77,740,533
REST: NC_009146.3:77,750,680 - 77,777,287


Blast NOA1 truncated BISBIS_MRNA5158 to even toed find single matches


Bos mutus (wild yak)
NOA1: LOC102278245: NW_005394063.1:222,876 - 235,199
rest: LOC102279088: NW_005394063.1:387,828 - 406,398
rest: LOC102278808: NW_005394063.1:251,029 - 269,624
LOC102286296 - Pseudo


Sus scrofa nitric oxide-associated protein 1 (LOC100626988)
Sus scrofa nitric oxide-associated protein 1-like (LOC100621115)

Felis catus
NOA1: NC_058371.1:159,336,482 - 159,352,467
rest: NC_058371.1:159,340,838 - 159,460,541


```

## Gene duplication

```md
## Taxonomy
x = duplication present
* Artiodactyla (even-toed ungulates & whales)
    * Ruminantia   
        * Pecora   x
        * Tragulina   -- no matches
    * Suina   
        * Suidae (pigs)   x
        * Tayassuidae (peccaries)   -- no matches
    * Tylopoda   
        * Camelidae   x + inversion/transposition
    * Whippomorpha   
        * Ancodonta    x
        * Cetacea (whales)  x


Bison bison bison  - Pecora
NOA1: NW_011495020.1: 4,269,634..4,280,564
REST: LOC105002870: NW_011495020.1:	complement(4,295,916..4,311,825)
REST: ENSBBBG00000020107 : NW_011495020.1:	complement(4,435,605..4,450,331)
NOA1: LOC105002818 : NW_011495020.1: 4,413,539..4,419,383 - Pseudo
distance between noa1 = 132,975  - same strand

Hippopotamus amphibius  - Ancodonta  
noa1: LOC130848280 : NC_080188.1: complement(31,546,126..31,558,411)
noa1: LOC130850065 : NC_080188.1: complement(31,376,379..31,379,252)
rest: LOC130848279 : NC_080188.1:31,514,904..31,546,393
rest: LOC130849151 : NC_080188.1:31,313,824..31,347,984
distance between noa1 = 166,874  - same strand

Camelus dromedarius  - Camelidae   
noa LOC105091800: NC_087436.1: complement(60,899,913..60,934,646)
noa LOC105091603: NC_087436.1:	84,062,918..84,070,109
rest: LOC105091557:	complement(84,069,264..84,106,196)
rest: LOC105102812: 60,892,783..60,912,714
distance between noa1 = 23,128,272  - different strand


Moschiola meminna - Tragulina 
No significant similarity to any of the 4 proteins.


### Closest relatives  
x = duplication absent
* Laurasiatheria     - Superorder
    * Artiodactyla (even-toed ungulates & whales)
    * Carnivora (carnivores)   x
    * Chiroptera (bats)   x
    * Eulipotyphla (hedgehogs, shrews, moles and others)   x
    * Perissodactyla (odd-toed ungulates)   x
    * Pholidota (pangolins)   x


* Laurasiatheria     - Superorder
    * Artiodactyla (even-toed ungulates & whales)
    * Carnivora (carnivores)   x
        * Caniformia   
        * Feliformia   x
    * Chiroptera (bats)   x
        * Yangochiroptera   
        * Yinpterochiroptera   x
    * Eulipotyphla (hedgehogs, shrews, moles and others)   x
        * Erinaceidae (hedgehogs)   
        * Solenodontidae   
        * Soricidae (shrews)   
        * Talpidae (moles, shrew-moles, and desmans)   
    * Perissodactyla (odd-toed ungulates)   x
        * Equidae (horses)   x
        * Rhinocerotidae (rhinoceroses)   x
        * Tapiridae (tapirs)   x
    * Pholidota (pangolins)   x
        * Manidae (pangolins)   

```

