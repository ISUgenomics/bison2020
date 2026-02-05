Got proteins file for 3 species from Rick. Protein sequences were downloaded from ncbi (details in 01_Ortho.md) for 11 species. Catagonus wagneri proteome was downloaded from uniprot. No annotations were found for Tragulus kanchil, so BUSCCO run with augustus was used to get the Eukaryota BUSCO gene gff files. The gffs were concatenated and reformatted for downstream use. Gffread was used to extract the protein sequences that were then used for further analysis. 
Orthofinder with diamond and default inputs was used to make a species tree with the protein sequences from 16 species.

orthofinder/2.5.5-py310-azfukyj
diamond/2.0.15-4c4o2ux
