# Raw data

* ceres: /project/elk_bison_genomics/rawdata/bison
* 2020/01/10

Downloaded from ISU DNA sequencing facility by Darrell and then transferred into raw data folder.

Softlink into working directory

* /project/elk_bison_genomics/Severin/bison

```
ls ../../rawdata/bison/olsen_191017/*.tar | xargs -I xx ln -s xx
```

untar all the files

```
ls *.tar | xargs -I xx echo "tar -xvf xx &"

tar -xvf 1_28882_Bison1-1_GridIONX5_1621.tar &
tar -xvf 1_28883_Bison1-2_GridIONX5_1621.tar &
tar -xvf 1_28884_Bison1-3_GridIONX5_1621.tar &
tar -xvf 1_28885_Bison1-4_GridIONX5_1621.tar &
tar -xvf 1_28886_Bison1-5_GridIONX5_1621.tar &
tar -xvf 1_28887_Bison2-1_GridIONX5_1621.tar &
tar -xvf 1_28888_Bison2-2_GridIONX5_1621.tar &
tar -xvf 1_28889_Bison2-3_GridIONX5_1621.tar &
tar -xvf 1_28890_Bison2-4_GridIONX5_1621.tar &
tar -xvf 1_28891_Bison2-5_GridIONX5_1621.tar &
```

# Transferred raw data to Nova

* 2020/01/14
* Nova: /work/gif/severin/Olsen/00_rawdata


Created a folder for Olsen's work and made softlinks to the raw data that is in the archiveNova folder

```
ls /work/gif/archiveNova/Olsen/bison/*.tar | xargs -I xx ln -s xx
```

Need to untar these files to work on them.
```
ls *.tar | xargs -I xx echo "tar -xvf xx &"
tar -xvf 1_28882_Bison1-1_GridIONX5_1621.tar &
tar -xvf 1_28883_Bison1-2_GridIONX5_1621.tar &
tar -xvf 1_28884_Bison1-3_GridIONX5_1621.tar &
tar -xvf 1_28885_Bison1-4_GridIONX5_1621.tar &
tar -xvf 1_28886_Bison1-5_GridIONX5_1621.tar &
tar -xvf 1_28887_Bison2-1_GridIONX5_1621.tar &
tar -xvf 1_28888_Bison2-2_GridIONX5_1621.tar &
tar -xvf 1_28889_Bison2-3_GridIONX5_1621.tar &
tar -xvf 1_28890_Bison2-4_GridIONX5_1621.tar &
tar -xvf 1_28891_Bison2-5_GridIONX5_1621.tar &
```

* 2020/01/15

Discovered that 1_28891_Bison2-5_GridIONX5_1621.tar was incorrectly uploaded and was a duplicate of 1_28890_Bison2-4_GridIONX5_1621.tar.  After speaking with Mike Baker he uploaded the correct file and I have redownloaded it to both Ceres and to Nova.


```
pip install --user numpy
pip install --user pauvre
```


## Untar and unzip all of the tar.gz files

they contain fastq and fast5 files.

```
tar -zxvf 1417_092719_Bison1-1.tar.gz &
tar -zxvf 1417_093019_Bison-1-2.tar.gz &
tar -zxvf 1417_093019_Bison-1-3.tar.gz &
tar -zxvf 1417_093019_Bison-1-4.tar.gz &
tar -zxvf 1417_093019_Bison-1-5.tar.gz &
tar -zxvf 1417_093019_Bison-2-1.tar.gz &
tar -zxvf 1417_100219_Bison-2-2.tar.gz &
tar -zxvf 1417_100219_Bison-2-3.tar.gz &
tar -zxvf 1417_100219_Bison-2-4.tar.gz &
tar -zxvf 1417_100219_Bison-2-5.tar.gz &
```
