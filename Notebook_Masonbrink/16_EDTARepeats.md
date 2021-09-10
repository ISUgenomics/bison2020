# Run EDTA for two sources of repeats
```
/work/gif/remkv6/Olsen/Bison/11_EDTA

ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta

#I had to clear out the .bashrc, as there were conflicts with python packages

echo "ml edta/1.9.4; run_edta_simg EDTA.pl --genome BisonbisonGenome.fasta --anno 1 --threads 36" >edtaRun.sh
```
