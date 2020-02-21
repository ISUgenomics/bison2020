## Need to remove adapters and chimeras from the nanopore reads

### Porechop installation
```
#/work/gif/remkv6/Olsen/02_poreChop

ml miniconda3

conda create -n porechop python=3
source activate porechop
git clone https://github.com/rrwick/Porechop.git
cd Porechop
python3 setup.py install --user

porechop --version
0.2.4


```


### Run porechop
```
#/work/gif/remkv6/Olsen/02_poreChop/Porechop

ln -s ../../01_nanoplot/AllNanoporeReads.fastq

echo "ml miniconda3; source activate porechop; porechop -i AllNanoporeReads.fastq -o TrimmedReadsAllNanopore.fastq --format fastq.gz" >porechop.sh
```
