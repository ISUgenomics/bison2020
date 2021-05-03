# Run EDTA for two sources of repeats
```
/work/gif/remkv6/Olsen/Bison/11_EDTA
ln -s /work/gif/archiveNova/Olsen/bison/PhaseGenomicRound2Genome/PGA_assembly.fasta
echo "ml edta; run_edta_simg EDTA.pl --genome PGA_assembly.fasta --anno --threads 36" >edtaRun.sh
```
