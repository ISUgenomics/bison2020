# investigate unmapped nanopore reads to see content


### Extract the unmapped reads
```
/work/gif/remkv6/Olsen/Bison/08_Blobtools/01_NanoporeMapping
samtools view  -f 4 AllNanoporeReads_PGA_assembly_minimap2.sam |samtools fastq - >unmapped.fastq

#convert to fasta
sed -n '1~4s/^@/>/p;2~4p' unmapped.fastq >unmapped.fasta


#run the blast
sh runMegablast.sh unmapped.fasta
```

runMegablast.sh
```
#!/bin/bash
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/taxdb.tar.gz
tar -zxvf taxdb.tar.gz
ml gcc/10.2.0-zuvaafu; ml blast-plus/2.11.0-py3-4pqzweg
FASTA="$1"
blastn \
-query ${FASTA} \
-db /work/gif/databases/Blast/NT-DB/nt \
-outfmt '6 qseqid staxids bitscore std sscinames sskingdoms stitle' \
-culling_limit 10 \
-num_threads 36 \
-evalue 1e-3 \
-out ${FASTA%.**}.vs.nt.cul5.1e25.megablast.out

```



### Explore results
```


#how many reads had at least a 1kb hit to something in NT
less unmapped.vs.nt.cul5.1e25.megablast.out |sort -k1,1 -u |sort -k7,7nr |awk '$7>999' |cut -f 15 |sort |uniq -c |sort -k1,1nr |less
185 Bos taurus
181 Bos mutus
132 uncultured organism
 51 Ovis canadensis canadensis
 46 Babesia bigemina
 43 Homo sapiens
 38 Bison bonasus
 32 Babesia ovata
 29 Clostridium botulinum
 13 Mycoplasma ovis str. Michigan
 11 eukaryotic synthetic construct
  9 Moraxella bovis
  7 Pseudomonas psychrophila
  6 Sus scrofa
  4 Psychrobacter sp. PAMC27889
  3 Brochothrix thermosphacta
  3 Cutibacterium acnes
  3 Psychrobacter cryohalolentis
  3 Shewanella baltica
  3 Shewanella baltica BA175
  3 Shewanella putrefaciens
  3 Stenotrophomonas maltophilia


# What wer the top ten largest reads mapping to in NT
992033cc-6572-4e04-8474-76a1fd900be0    1415773 20336   992033cc-6572-4e04-8474-76a1fd900be0    CP006935.1      83.620  22533   2796    672     3992    25936   1       22226   0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
0dfdd865-daa6-4d55-acbb-1ddc0dfb7131    1415773 13032   0dfdd865-daa6-4d55-acbb-1ddc0dfb7131    CP006935.1      80.171  18660   2695    772     11803   29835   268409  286690  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
e4aba1f9-d51f-46e3-956d-c7879cb6d4c9    1415773 10970   e4aba1f9-d51f-46e3-956d-c7879cb6d4c9    CP006935.1      79.985  16003   2295    720     1       15410   196590  180903  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
f51ccf36-f73d-4471-a593-8cf31a3a3b0d    122355  21891   f51ccf36-f73d-4471-a593-8cf31a3a3b0d    CP049044.1      92.832  15486   506     445     1856    17025   250831  235634  0.0     Pseudomonas psychrophila
        Bacteria        Pseudomonas psychrophila strain KM02 chromosome, complete genome
ce0d9a2a-6105-49d8-a72a-ddce2797e464    1415773 7718    ce0d9a2a-6105-49d8-a72a-ddce2797e464    CP006935.1      80.014  11273   1584    539     28545   39414   203802  192796  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
42f96ea0-003a-4f35-9e90-0da18c609fcc    1415773 6835    42f96ea0-003a-4f35-9e90-0da18c609fcc    CP006935.1      79.503  10499   1469    534     16      10075   278725  268471  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
1d0c0164-e204-4757-b469-a0b211030f63    1415773 6632    1d0c0164-e204-4757-b469-a0b211030f63    CP006935.1      81.484  8490    1207    298     14030   22280   151956  143593  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
1a556fd8-0100-4b36-8963-c6cd978cae5a    1415773 5478    1a556fd8-0100-4b36-8963-c6cd978cae5a    CP006935.1      81.025  7299    1030    282     2       7090    591748  598901  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
35bba22e-6bf0-4d48-8bc9-eab202b0430f    1415773 4486    35bba22e-6bf0-4d48-8bc9-eab202b0430f    CP006935.1      79.492  6812    1013    298     18      6577    274807  281486  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome
36836a83-e6ac-43f1-8bc6-5622d99c0568    1415773 4815    36836a83-e6ac-43f1-8bc6-5622d99c0568    CP006935.1      80.565  6622    979     244     3       6432    147437  153942  0.0     Mycoplasma ovis str. Michigan   Bacteria        Mycoplasma ovis str. Michigan, complete genome




```
