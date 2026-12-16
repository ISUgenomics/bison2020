# Create an illustration to describe the duplications in each species

### Identify genes 

```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes

for f in ../../../../09_DuplicationInvestigation/01_GenomeThreaderAlignments/*fasta ; do ln -s $f;done

#had to remove bison dups and the c.hircus and s.scrofa assemblies are not the correct ones to softlink.

samtools faidx ../../../../09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/02_SwapChircus/GCF_001704415.2_ARS1.2_genomic.fna NC_030813.1 >CHircusCorrectNC_030813.1.fasta
samtools faidx ../../../../09_DuplicationInvestigation/01_GenomeThreaderAlignments/01_TruncatedAlignment/03_SwapSusScrofa/GCF_000003025.6_Sscrofa11.1_genomic.fna NC_010450.4 >SscrofaCorrectNC_010450.4.fasta

ml augustus

for f in *fasta; do echo "augustus --species=human --gff3=on "$f" > "${f%.*}".augustusout" ;done >augustus.sh
```


Used chatgpt to extract 100kb coordinates around each of the two duplications, camel had far apart duplications so 50kb on each side of both duplications. 50kb surrounding dolphin's transposition as well. 


**Coordinates of interest** 
```
JAIOJX010000025.1:138959834-139541890
NC_089270.1:41949609-42450604
Chromosome_06:5270155-5680108
NC_030813.1:72660000-73050000
NC_056059.1:72798373-73200292
NC_059163.1:44908537-45329734
Chromosome_06_pilon:45260005-45659998
NC_037333.1:72070967-72461730
NC_080188.1:31137944-31668314
NC_090827.1:75371912-75962669
NC_047038.1:75649265-76250403
NC_087436.1:83989263-84210199
NC_087436.1:60802525-60994024
NC_062553.1:55720891-56141056
NC_010450.4:55930000-56365000
NC_047044.1:51894744-51997847
PVHT020000886.1:30340000-30600000 
NC_052179.1:141580000-141840000
```

Use these coordinates to extract the correct regions from the gffs
```bash
/work/gif3/masonbrink/Olsen/01_Bison/01_Dotplots/04_ntsynt/01_Cattle_Elk/01_AllSingleChromosomes

vi target_regions.tsv
sed -i 's/:/\t/g' target_regions.tsv
sed -i 's/-/\t/g' target_regions.tsv

#convert augustus output to gff3
for f in *augustusout; do     { echo "##gff-version 3"; awk 'BEGIN{FS=OFS="\t"} !/^#/ && NF==9 {print}' "$f"; } > "${f%.out}.gff3"; done

cat *augustusout.gff3 >AllGFF3s.gff3

#gets the gff for each gff gene entry for each species and combines. 
awk 'BEGIN{FS=OFS="\t"} NR==FNR{chr[NR]=$1;start[NR]=$2;end[NR]=$3;n=NR;next} $0!~/^#/ && $3=="gene"{for(i=1;i<=n;i++) if($1==chr[i] && $4<=end[i] && $5>=start[i]){print;break}}' target_regions.tsv AllGFF3s.gff3 > target_genes.gff3

awk 'BEGIN{FS=OFS="\t"} NR==FNR{chr[NR]=$1;start[NR]=$2;end[NR]=$3;n=NR;next} $0!~/^#/ && $3=="gene"{for(i=1;i<=n;i++) if($1==chr[i] && $4<=end[i] && $5>=start[i]){print;break}}' target_regions.tsv AllGFF3s.gff3 > target_genes.gff3


#extracts the protein fasta file and prints the genome filename in the fasta header
for f in *.augustusout; do perl -ne 'BEGIN{open R,"target_regions.tsv";while(<R>){chomp;@f=split/\t/;push @{$r{$f[0]}},[$f[1],$f[2]]}} if(/^# start gene (\S+)/){$id=$1;$keep=0;$prot="";$inprot=0} elsif(/^(\S+)\tAUGUSTUS\tgene\t(\d+)\t(\d+)/){$chr=$1;$s=$2;$e=$3;for $x(@{$r{$chr}||[]}){if($s<=$x->[1] && $e>=$x->[0]){$keep=1;last}}} elsif(/^# protein sequence = \[(.*)/){$prot=$1;$inprot=1;if($prot=~s/\]$//){$inprot=0}} elsif($inprot && /^# (.*)/){$x=$1;if($x=~s/\]$//){$inprot=0}$prot.=$x} elsif(/^# end gene/ && $keep && $prot ne ""){$name=$ARGV;$name=~s!.*/!!;$name=~s/\.augustusout$//;print ">$name|$id\n$prot\n"}' "$f"; done > target_proteins.faa



#Blast these proteins to get gene order

wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/taxdb.tar.gz
tar -zxvf taxdb.tar.gz

sh runMegablastNR.sh target_proteins.faa

#runMegablastNR.sh############################################################
#!/bin/bash
#wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/taxdb.tar.gz
#tar -zxvf taxdb.tar.gz

#ml  diamond
FASTA="$1"
diamond blastp \
--query ${FASTA} \
-d  /ptmp/persistent/BioDatabase/diamond/current/nr.dmnd \
--outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore stitle \
--strand both \
--query-cover .8 \
--id 0.9  > ${FASTA%.*}.vs.nr.diamond.out
###########################################
```

### Combine genes with annotations repeats and duplication homology coordinates for final figure dissection


**get repeats**
```bash
 ln -s /work/gif3/masonbrink/Olsen/01_Bison/09_DuplicationInvestigation/01_GenomeThreaderAlignments/02_RepeatsOnBorders/AllRepeatsAllSpecies.gff3

awk 'BEGIN{FS=OFS="\t"} NR==FNR{chr[NR]=$1;start[NR]=$2;end[NR]=$3;n=NR;next} $0!~/^#/ && NF>=9{for(i=1;i<=n;i++) if($1==chr[i] && $4<=end[i] && $5>=start[i]){print;break}}' target_regions.tsv AllRepeatsAllSpecies.gff3 > target_repeats.gff3
```

**add annotations to gene gff3**
```bash
 less uniquetarget_proteins.vs.nr.diamond.out |sort -k1,1 -u |cut -f 1,13 >functional_annotations.txt


I had gpt combine the func annotations here. target_genes_functional_annotations.gff3
```

**get duplication loci**
```bash
JAIOJX010000025.1:139059834-139240566
JAIOJX010000025.1:139248668-139441890
NC_089270.1:42049609-42200028
NC_089270.1:42200185-42350604
Chromosome_06:5370155-5460016
Chromosome_06:5510494-5580108
NC_030813.1:72760000-72810000
NC_030813.1:72900000-72950000
NC_056059.1:72898373-72960407
NC_056059.1:73028980-73100292
NC_059163.1:45008537-45079343
NC_059163.1:45159111-45229734
Chromosome_06_pilon:45360005-45430189
Chromosome_06_pilon:45509927-45559998
NC_037333.1:72170967-72231623
NC_037333.1:72291730-72361730
NC_080188.1:31237944-31388138
NC_080188.1:31397472-31568314
NC_090827.1:75471912-75672292
NC_090827.1:75681590-75862669
NC_047038.1:75749265-75940113
NC_047038.1:75939088-76150403
NC_087436.1:84039263-84160199
NC_087436.1:60852525-60944024
NC_062553.1:55820891-55901055
NC_062553.1:55960893-56041056
NC_010450.4:56030000-56110000
NC_010450.4:56190000-56265000
NC_047044.1:51944744-51947847
PVHT020000886.1:30440000-30500000
NC_052179.1:141680000-141740000
```


**Combine all annotations**

```bash
cat DuplicationLocus.gff3 target_genes_functional_annotations.gff3 <(sed 's/\tmRNA\t/\tRepeat\t/g' target_repeats.gff3) |sort -k1,1V -k4,5n >Gff3OfAllDuplicateRepeatsGenes.gff3
```

### Create duplication plot
```
Rscript plot_duplicate_regions.R
```

**plot_duplicate_regions.R**

```Rscript
#!/usr/bin/env Rscript

suppressPackageStartupMessages({
    library(ggplot2)
    library(gggenes)
    library(dplyr)
    library(stringr)
    library(readr)
    library(grid)
    library(scales)
})

# ============================================================
# INPUT / OUTPUT
# ============================================================

gff_file <- "Gff3OfAllDuplicateRepeatsGenes.gff3"

output_pdf <- "REST_NOA1_duplicate_regions_species_grouped.pdf"
output_png <- "REST_NOA1_duplicate_regions_species_grouped.png"


# ============================================================
# REGIONS + SPECIES
#
# NOTE:
# JAIOJX010000025.1 is T. kanchil, NOT D. dama.
# ============================================================

regions <- tribble(
    ~seqid,                   ~region_start, ~region_end, ~region,               ~species,

    "JAIOJX010000025.1",       138959834,     139541890,  "JAIOJX010000025.1",   "T. kanchil",
    "NC_089270.1",              41949609,      42450604,  "NC_089270.1",          "M. reevesi",
    "Chromosome_06",              5270155,       5680108,  "Chromosome_06",         "C. canadensis",
    "NC_030813.1",              72660000,      73050000,  "NC_030813.1",          "C. hircus",
    "NC_056059.1",              72798373,      73200292,  "NC_056059.1",          "O. aries",
    "NC_059163.1",              44908537,      45329734,  "NC_059163.1",          "B. bubalis",
    "Chromosome_06_pilon",      45260005,      45659998,  "Chromosome_06_pilon",   "B. bison",
    "NC_037333.1",              72070967,      72461730,  "NC_037333.1",          "B. taurus",
    "NC_080188.1",              31137944,      31668314,  "NC_080188.1",          "H. amphibius",
    "NC_090827.1",              75371912,      75962669,  "NC_090827.1",          "E. robustus",
    "NC_047038.1",              75649265,      76250403,  "NC_047038.1",          "T. truncatus",

    "NC_087436.1",              60802525,      60994024,  "NC_087436.1_A",        "C. dromedarius",
    "NC_087436.1",              83989263,      84210199,  "NC_087436.1_B",        "C. dromedarius",

    "NC_062553.1",              55720891,      56141056,  "NC_062553.1",          "P. africanus",
    "NC_010450.4",              55930000,      56365000,  "NC_010450.4",          "S. scrofa",

    "NC_047044.1",              51894744,      51997847,  "NC_047044.1",          "T. truncatus",

    "PVHT020000886.1",          30340000,      30600000,  "PVHT020000886.1",      "C. wagneri",

    "NC_052179.1",             141580000,     141840000,  "NC_052179.1",          "E. asinus"
) %>%
    mutate(
        region_span =
            region_end -
            region_start +
            1,

        size_kb =
            round(
                region_span / 1000,
                1
            )
    )


# ============================================================
# PRESERVE REGION ORDER
# ============================================================

region_order <- regions$region


# ============================================================
# EXPLICIT SPECIES ORDER
#
# THIS IS THE DESIRED TOP-TO-BOTTOM ORDER.
# ============================================================

species_order <- c(
    "T. kanchil",
    "M. reevesi",
    "C. canadensis",
    "C. hircus",
    "O. aries",
    "B. bubalis",
    "B. bison",
    "B. taurus",
    "H. amphibius",
    "E. robustus",
    "T. truncatus",
    "E. asinus",
    "C. dromedarius",
    "C. wagneri",
    "P. africanus",
    "S. scrofa"
)


# ggplot places low numeric y values at the bottom.
# Reverse the factor levels so species_order appears
# top-to-bottom exactly as written above.

species_levels <- rev(
    species_order
)


# ============================================================
# VERIFY SPECIES MAPPINGS
# ============================================================

missing_species <- setdiff(
    species_order,
    unique(regions$species)
)

unexpected_species <- setdiff(
    unique(regions$species),
    species_order
)


if (length(missing_species) > 0) {

    warning(
        "Species in species_order but absent from regions: ",
        paste(
            missing_species,
            collapse = ", "
        )
    )
}


if (length(unexpected_species) > 0) {

    warning(
        "Species in regions but absent from species_order: ",
        paste(
            unexpected_species,
            collapse = ", "
        )
    )
}


# ============================================================
# READ GFF3
#
# Do NOT use comment="#".
#
# RepeatMasker class information is stored after # in
# column 9.
# ============================================================

gff_lines <- read_lines(
    gff_file
)

gff_lines <- gff_lines[
    !str_starts(
        gff_lines,
        "#"
    ) &
    gff_lines != ""
]


gff <- read_tsv(

    I(
        paste(
            gff_lines,
            collapse = "\n"
        )
    ),

    col_names = c(
        "seqid",
        "source",
        "type",
        "start",
        "end",
        "score",
        "strand",
        "phase",
        "attributes"
    ),

    col_types = cols(
        seqid = col_character(),
        source = col_character(),
        type = col_character(),
        start = col_double(),
        end = col_double(),
        score = col_character(),
        strand = col_character(),
        phase = col_character(),
        attributes = col_character()
    )
)


# ============================================================
# ATTRIBUTE PARSER
# ============================================================

extract_attribute <- function(
    x,
    key
) {

    pattern <-
        paste0(
            "(?:^|;)",
            key,
            "=([^;]+)"
        )

    str_match(
        x,
        pattern
    )[,2]
}


gff <- gff %>%
    mutate(

        feature_id =
            extract_attribute(
                attributes,
                "ID"
            ),

        functional_annotation =
            extract_attribute(
                attributes,
                "functional_annotation"
            )
    )


# ============================================================
# MATCH FEATURES TO SELECTED WINDOWS
# ============================================================

gff_regions <- inner_join(

    gff,
    regions,

    by = "seqid",

    relationship =
        "many-to-many"

) %>%

    filter(
        start <= region_end,
        end >= region_start
    )


# ============================================================
# CONVERT TO POSITION WITHIN SELECTED REGION
# ============================================================

gff_regions <- gff_regions %>%

    mutate(

        clipped_start =
            pmax(
                start,
                region_start
            ),

        clipped_end =
            pmin(
                end,
                region_end
            ),

        plot_start =
            clipped_start -
            region_start,

        plot_end =
            clipped_end -
            region_start,

        plot_mid =
            (
                plot_start +
                plot_end
            ) / 2
    )


# ============================================================
# AUTOMATIC ORIENTATION
#
# Duplication1 should normally occur first.
# ============================================================

duplication_orientation <- gff_regions %>%

    filter(

        source ==
            "minimap2",

        type ==
            "gene",

        feature_id %in%
            c(
                "Duplication1",
                "Duplication2",
                "Duplication3"
            )
    ) %>%

    mutate(

        duplication_mid =
            (
                plot_start +
                plot_end
            ) / 2
    ) %>%

    group_by(
        region
    ) %>%

    summarise(

        duplication1_mid =

            if (
                any(
                    feature_id ==
                        "Duplication1"
                )
            ) {

                mean(
                    duplication_mid[
                        feature_id ==
                            "Duplication1"
                    ]
                )

            } else {

                NA_real_
            },


        other_duplication_mid =

            if (
                any(
                    feature_id %in%
                        c(
                            "Duplication2",
                            "Duplication3"
                        )
                )
            ) {

                min(
                    duplication_mid[
                        feature_id %in%
                            c(
                                "Duplication2",
                                "Duplication3"
                            )
                    ]
                )

            } else {

                NA_real_
            },

        .groups =
            "drop"
    ) %>%

    mutate(

        flip_region =

            !is.na(
                duplication1_mid
            ) &

            !is.na(
                other_duplication_mid
            ) &

            duplication1_mid >
                other_duplication_mid
    )


# ============================================================
# ORIENTATION TABLE
#
# MANUAL OVERRIDES:
#
# 1. NC_087436.1_A:
#    flip so IGFBP7 is on the left.
#
# 2. NC_052179.1:
#    force E. asinus to flip.
# ============================================================

orientation_table <- regions %>%

    select(
        region
    ) %>%

    left_join(
        duplication_orientation,
        by = "region"
    ) %>%

    mutate(

        flip_region =
            ifelse(
                is.na(
                    flip_region
                ),
                FALSE,
                flip_region
            ),

        flip_region =
            case_when(

                region ==
                    "NC_087436.1_A" ~
                    TRUE,

                region ==
                    "NC_052179.1" ~
                    TRUE,

                TRUE ~
                    flip_region
            )
    )


# ============================================================
# REPORT ORIENTATIONS
# ============================================================

cat("\n")
cat("============================================\n")
cat("Region orientation\n")
cat("============================================\n")

print(
    orientation_table %>%
        select(
            region,
            flip_region
        )
)

cat("\n")
cat("Manual orientation overrides:\n")
cat("  NC_087436.1_A = FLIPPED\n")
cat("  NC_052179.1   = FLIPPED\n")
cat("\n")


# ============================================================
# APPLY ORIENTATION
# ============================================================

gff_regions <- gff_regions %>%

    left_join(

        orientation_table %>%
            select(
                region,
                flip_region
            ),

        by =
            "region"
    ) %>%

    mutate(

        original_plot_start =
            plot_start,

        original_plot_end =
            plot_end,

        plot_start =
            ifelse(
                flip_region,

                region_span -
                    original_plot_end,

                original_plot_start
            ),

        plot_end =
            ifelse(
                flip_region,

                region_span -
                    original_plot_start,

                original_plot_end
            ),

        plot_mid =
            (
                plot_start +
                plot_end
            ) / 2
    )


# ============================================================
# ROBUST GENE SYMBOL PARSER
# ============================================================

get_gene_symbol <- function(
    annotation
) {

    case_when(

        is.na(annotation) ~
            NA_character_,

        # REST

        str_detect(
            annotation,
            regex(
                "RE1-silencing transcription factor|\\bREST\\b",
                ignore_case = TRUE
            )
        ) ~
            "REST",

        # NOA1

        str_detect(
            annotation,
            regex(
                "nitric oxide-associated protein(?: 1)?|\\bNOA1\\b",
                ignore_case = TRUE
            )
        ) ~
            "NOA1",

        # POLR2B / RPB2

        str_detect(
            annotation,
            regex(
                "DNA-directed RNA polymerase II subunit RPB2|\\bPOLR2B\\b|\\bRPB2\\b",
                ignore_case = TRUE
            )
        ) ~
            "POLR2B",

        # IGFBP7

        str_detect(
            annotation,
            regex(
                "insulin-like growth factor-binding protein 7|\\bIGFBP7\\b",
                ignore_case = TRUE
            )
        ) ~
            "IGFBP7",

        # SPINK2

        str_detect(
            annotation,
            regex(
                "serine protease inhibitor Kazal-type 2|\\bSPINK2\\b",
                ignore_case = TRUE
            )
        ) ~
            "SPINK2",

        # FTH1

        str_detect(
            annotation,
            regex(
                "ferritin heavy chain|\\bFTH1\\b",
                ignore_case = TRUE
            )
        ) ~
            "FTH1",

        # CRIP3

        str_detect(
            annotation,
            regex(
                "cysteine-rich protein 3|\\bCRIP3\\b",
                ignore_case = TRUE
            )
        ) ~
            "CRIP3",

        # CFDP2

        str_detect(
            annotation,
            regex(
                "craniofacial development protein 2|\\bCFDP2\\b",
                ignore_case = TRUE
            )
        ) ~
            "CFDP2",

        # ZNF33B

        str_detect(
            annotation,
            regex(
                "zinc finger protein 33B|\\bZNF33B\\b",
                ignore_case = TRUE
            )
        ) ~
            "ZNF33B",

        # PABPC4L

        str_detect(
            annotation,
            regex(
                "polyadenylate-binding protein 4-like|\\bPABPC4L\\b",
                ignore_case = TRUE
            )
        ) ~
            "PABPC4L",

        # LAMTOR2

        str_detect(
            annotation,
            regex(
                "ragulator complex protein LAMTOR2|\\bLAMTOR2\\b",
                ignore_case = TRUE
            )
        ) ~
            "LAMTOR2",

        # BAG6

        str_detect(
            annotation,
            regex(
                "proline-rich protein bag6|\\bBAG6\\b",
                ignore_case = TRUE
            )
        ) ~
            "BAG6",

        # IFI44

        str_detect(
            annotation,
            regex(
                "interferon-induced protein 44|\\bIFI44\\b",
                ignore_case = TRUE
            )
        ) ~
            "IFI44",

        # RPS2

        str_detect(
            annotation,
            regex(
                "40S ribosomal protein S2|\\bRPS2\\b",
                ignore_case = TRUE
            )
        ) ~
            "RPS2",

        # KICSTOR2

        str_detect(
            annotation,
            regex(
                "KICSTOR subunit 2|\\bKICSTOR2\\b",
                ignore_case = TRUE
            )
        ) ~
            "KICSTOR2",

        # SRGAP1

        str_detect(
            annotation,
            regex(
                "SLIT-ROBO Rho GTPase-activating protein 1|\\bSRGAP1\\b",
                ignore_case = TRUE
            )
        ) ~
            "SRGAP1",

        # COPZ1

        str_detect(
            annotation,
            regex(
                "coatomer subunit zeta-1|\\bCOPZ1\\b",
                ignore_case = TRUE
            )
        ) ~
            "COPZ1",

        # REVERSE TRANSCRIPTASE

        str_detect(
            annotation,
            regex(
                "reverse transcriptase",
                ignore_case = TRUE
            )
        ) ~
            "RT",

        TRUE ~
            NA_character_
    )
}


# ============================================================
# REGION LAYOUT
#
# Multiple regions from the same species are concatenated
# onto a single horizontal row.
# ============================================================

region_layout <- regions %>%

    left_join(

        orientation_table %>%
            select(
                region,
                flip_region
            ),

        by =
            "region"
    ) %>%

    mutate(

        region_order_index =
            match(
                region,
                region_order
            ),

        species_order_index =
            match(
                species,
                species_order
            )
    ) %>%

    arrange(
        species_order_index,
        region_order_index
    ) %>%

    group_by(
        species
    ) %>%

    mutate(
        block_number =
            row_number()
    ) %>%

    ungroup()


# ============================================================
# ARTIFICIAL GAP BETWEEN INDEPENDENT REGIONS
#
# This is a visual gap, not genomic distance.
# ============================================================

region_gap <-
    20000


region_layout <- region_layout %>%

    group_by(
        species
    ) %>%

    arrange(
        block_number,
        .by_group = TRUE
    ) %>%

    mutate(

        block_offset =
            cumsum(
                lag(
                    region_span +
                    region_gap,

                    default =
                        0
                )
            ),

        combined_start =
            block_offset,

        combined_end =
            block_offset +
            region_span
    ) %>%

    ungroup()


# ============================================================
# ADD COMBINED DISPLAY COORDINATES
# ============================================================

gff_regions <- gff_regions %>%

    left_join(

        region_layout %>%

            select(
                region,
                species,
                block_offset,
                combined_start,
                combined_end
            ),

        by =
            c(
                "region",
                "species"
            )
    ) %>%

    mutate(

        combined_plot_start =
            plot_start +
            block_offset,

        combined_plot_end =
            plot_end +
            block_offset,

        combined_plot_mid =
            (
                combined_plot_start +
                combined_plot_end
            ) / 2
    )


# ============================================================
# GENES
# ============================================================

genes <- gff_regions %>%

    filter(
        source ==
            "AUGUSTUS",

        type ==
            "gene"
    ) %>%

    mutate(

        gene_symbol =
            get_gene_symbol(
                functional_annotation
            ),

        forward =
            case_when(

                flip_region &
                    strand == "+" ~
                    FALSE,

                flip_region &
                    strand == "-" ~
                    TRUE,

                !flip_region &
                    strand == "+" ~
                    TRUE,

                !flip_region &
                    strand == "-" ~
                    FALSE,

                TRUE ~
                    TRUE
            ),

        y =
            as.numeric(
                factor(
                    species,
                    levels =
                        species_levels
                )
            )
    )


# ============================================================
# DUPLICATIONS
# ============================================================

duplications <- gff_regions %>%

    filter(
        source ==
            "minimap2",

        type ==
            "gene"
    ) %>%

    filter(
        feature_id %in%
            c(
                "Duplication1",
                "Duplication2",
                "Duplication3",
                "NotDuplicated"
            )
    ) %>%

    mutate(

        duplicate_set =
            feature_id,

        y =
            as.numeric(
                factor(
                    species,
                    levels =
                        species_levels
                )
            )
    )


# ============================================================
# REPEATS
# ============================================================

repeats <- gff_regions %>%

    filter(
        source ==
            "RepeatMasker",

        type ==
            "Repeat"
    ) %>%

    mutate(

        repeat_family =
            str_extract(
                attributes,
                "(?<=#)[^;[:space:]]+"
            ),

        repeat_class =
            case_when(

                str_detect(
                    repeat_family,
                    "^LINE/"
                ) ~
                    "LINE",

                str_detect(
                    repeat_family,
                    "^SINE/"
                ) ~
                    "SINE",

                str_detect(
                    repeat_family,
                    "^DNA/"
                ) ~
                    "DNA",

                str_detect(
                    repeat_family,
                    "^LTR/"
                ) ~
                    "LTR",

                TRUE ~
                    "Other repeat"
            ),

        y =
            as.numeric(
                factor(
                    species,
                    levels =
                        species_levels
                )
            )
    )


# ============================================================
# ASSIGN EACH GENE TO THE DUPLICATION WITH THE LARGEST
# PROPORTIONAL OVERLAP
# ============================================================

duplication_blocks_for_assignment <-
    duplications %>%

    filter(

        duplicate_set %in%
            c(
                "Duplication1",
                "Duplication2",
                "Duplication3"
            )
    )


assign_best_duplication <- function(
    reg,
    gene_start,
    gene_end
) {

    hits <-
        duplication_blocks_for_assignment[
            as.character(
                duplication_blocks_for_assignment$region
            ) ==
                as.character(reg) &

            duplication_blocks_for_assignment$start <=
                gene_end &

            duplication_blocks_for_assignment$end >=
                gene_start,
        ]


    if (
        nrow(hits) == 0
    ) {

        return(
            NA_character_
        )
    }


    gene_length <-
        gene_end -
        gene_start +
        1


    overlap_bp <-
        pmax(

            0,

            pmin(
                gene_end,
                hits$end
            ) -

            pmax(
                gene_start,
                hits$start
            ) +

            1
        )


    overlap_fraction <-
        overlap_bp /
        gene_length


    best_hit <-
        which.max(
            overlap_fraction
        )


    as.character(
        hits$duplicate_set[
            best_hit
        ]
    )
}


genes$duplicate_set <- mapply(

    assign_best_duplication,

    genes$region,
    genes$start,
    genes$end
)


# ============================================================
# GENE CLASSES / COPY LABELS
# ============================================================

genes <- genes %>%

    mutate(

        gene_class =
            case_when(

                duplicate_set %in%
                    c(
                        "Duplication1",
                        "Duplication2",
                        "Duplication3"
                    ) ~
                    "Gene in duplication",

                TRUE ~
                    "Flanking gene"
            ),


        display_label =
            case_when(

                gene_symbol ==
                    "REST" &
                duplicate_set ==
                    "Duplication1" ~
                    "RESTa",

                gene_symbol ==
                    "NOA1" &
                duplicate_set ==
                    "Duplication1" ~
                    "NOA1a",

                gene_symbol ==
                    "REST" &
                duplicate_set ==
                    "Duplication2" ~
                    "RESTb",

                gene_symbol ==
                    "NOA1" &
                duplicate_set ==
                    "Duplication2" ~
                    "NOA1b",

                gene_symbol ==
                    "REST" &
                duplicate_set ==
                    "Duplication3" ~
                    "RESTc",

                gene_symbol ==
                    "NOA1" &
                duplicate_set ==
                    "Duplication3" ~
                    "NOA1c",

                TRUE ~
                    gene_symbol
            )
    )


# ============================================================
# SPLIT DUPLICATION TYPES
# ============================================================

duplication1 <- duplications %>%
    filter(
        duplicate_set ==
            "Duplication1"
    )


duplication2 <- duplications %>%
    filter(
        duplicate_set ==
            "Duplication2"
    )


duplication3 <- duplications %>%
    filter(
        duplicate_set ==
            "Duplication3"
    )


notduplicated <- duplications %>%
    filter(
        duplicate_set ==
            "NotDuplicated"
    )


# ============================================================
# SPLIT REPEATS
# ============================================================

classified_repeats <- repeats %>%

    filter(

        repeat_class %in%
            c(
                "LINE",
                "SINE",
                "DNA",
                "LTR"
            )
    )


other_repeats <- repeats %>%

    filter(

        !repeat_class %in%
            c(
                "LINE",
                "SINE",
                "DNA",
                "LTR"
            )
    )


# ============================================================
# MINIMUM VISIBLE REPEAT WIDTH
# ============================================================

minimum_repeat_width <-
    1000


prepare_repeat_width <- function(
    df
) {

    df %>%

        mutate(

            repeat_mid =
                combined_plot_mid,

            actual_width =
                combined_plot_end -
                combined_plot_start,

            display_start =
                ifelse(

                    actual_width <
                        minimum_repeat_width,

                    repeat_mid -
                        minimum_repeat_width /
                        2,

                    combined_plot_start
                ),

            display_end =
                ifelse(

                    actual_width <
                        minimum_repeat_width,

                    repeat_mid +
                        minimum_repeat_width /
                        2,

                    combined_plot_end
                )
        )
}


classified_repeats <-
    prepare_repeat_width(
        classified_repeats
    )


other_repeats <-
    prepare_repeat_width(
        other_repeats
    )


# ============================================================
# GENE LABEL DATA
# ============================================================

gene_labels <- genes %>%

    filter(
        !is.na(
            display_label
        )
    )


# ============================================================
# AUTOMATIC LABEL-ONLY STAGGERING
#
# Gene arrows do NOT move.
#
# Only labels are placed on one of three vertical levels.
# ============================================================

assign_label_levels <- function(
    df
) {

    species_names <-
        unique(
            as.character(
                df$species
            )
        )


    out <-
        vector(
            "list",
            length(
                species_names
            )
        )


    for (
        r in seq_along(
            species_names
        )
    ) {

        current_species <-
            species_names[r]


        x <- df %>%

            filter(
                as.character(
                    species
                ) ==
                    current_species
            ) %>%

            arrange(
                combined_plot_mid
            )


        if (
            nrow(x) == 0
        ) {

            next
        }


        # ----------------------------------------------------
        # Determine the entire plotted width for this species.
        #
        # This is better than using region_span now that some
        # species contain multiple concatenated regions.
        # ----------------------------------------------------

        species_plot_span <-
            max(
                x$combined_end,
                na.rm = TRUE
            ) -
            min(
                x$combined_start,
                na.rm = TRUE
            )


        # ----------------------------------------------------
        # Approximate text width in plotting coordinates.
        #
        # Increase 0.010 if labels still overlap.
        # ----------------------------------------------------

        char_width_bp <-
            species_plot_span *
            0.010


        x <- x %>%

            mutate(

                label_half_width =
                    pmax(
                        nchar(
                            display_label
                        ),
                        4
                    ) *
                    char_width_bp /
                    2,

                label_left =
                    combined_plot_mid -
                    label_half_width,

                label_right =
                    combined_plot_mid +
                    label_half_width
            )


        lane_ends <-
            rep(
                -Inf,
                3
            )


        assigned_lane <-
            integer(
                nrow(x)
            )


        for (
            i in seq_len(
                nrow(x)
            )
        ) {

            chosen_lane <-
                NA_integer_


            for (
                lane in 1:3
            ) {

                if (
                    x$label_left[i] >
                        lane_ends[lane]
                ) {

                    chosen_lane <-
                        lane

                    break
                }
            }


            if (
                is.na(
                    chosen_lane
                )
            ) {

                chosen_lane <-
                    which.min(
                        lane_ends
                    )
            }


            assigned_lane[i] <-
                chosen_lane


            lane_ends[
                chosen_lane
            ] <-
                x$label_right[i]
        }


        x$label_level <-
            assigned_lane


        out[[r]] <-
            x
    }


    bind_rows(
        out
    )
}


gene_labels <-
    assign_label_levels(
        gene_labels
    )


# ============================================================
# LABEL HEIGHTS
# ============================================================

gene_labels <- gene_labels %>%

    mutate(

        label_y =
            case_when(

                label_level ==
                    1 ~
                    y + 0.19,

                label_level ==
                    2 ~
                    y + 0.30,

                label_level ==
                    3 ~
                    y + 0.41,

                TRUE ~
                    y + 0.19
            )
    )


# ============================================================
# LEADER LINES
# ============================================================

gene_label_leaders <- gene_labels %>%

    filter(
        label_level >
            1
    ) %>%

    mutate(

        leader_y_start =
            y + 0.08,

        leader_y_end =
            label_y -
            0.025
    )


# ============================================================
# DUPLICATION LABEL DATA
# ============================================================

duplication_labels <- duplications %>%

    mutate(

        label_x =
            (
                combined_plot_start +
                combined_plot_end
            ) / 2
    )


# ============================================================
# CONTIG / BLOCK LABELS
# ============================================================

block_labels <- region_layout %>%

    mutate(

        y =
            as.numeric(
                factor(
                    species,
                    levels =
                        species_levels
                )
            ),

        block_y =
            y -
            0.27,

        block_x =
            (
                combined_start +
                combined_end
            ) / 2
    )


# ============================================================
# SPECIES LABELS
#
# Because species_levels is reversed, these numeric positions
# yield the requested TOP-TO-BOTTOM order.
# ============================================================

species_labels <- tibble(

    species =
        species_order,

    y =
        rev(
            seq_along(
                species_order
            )
        )
)


# ============================================================
# CHECK FINAL SPECIES ORDER
# ============================================================

cat("============================================\n")
cat("Final top-to-bottom species order\n")
cat("============================================\n")

print(
    species_labels %>%
        arrange(
            desc(y)
        )
)

cat("\n")


# ============================================================
# MAXIMUM ROW LENGTH
# ============================================================

species_span <- region_layout %>%

    group_by(
        species
    ) %>%

    summarise(

        species_length =
            max(
                combined_end
            ),

        .groups =
            "drop"
    )


max_species_span <-
    max(
        species_span$species_length
    )


# ============================================================
# COLORS
# ============================================================

flanking_gene_color <-
    "#A7A9AC"

duplication_gene_color <-
    "#4A90E2"


repeat_colors <- c(

    "LINE" =
        "#E91E63",

    "SINE" =
        "#7E57C2",

    "DNA" =
        "#4285D4",

    "LTR" =
        "#2FAE65"
)


other_repeat_color <-
    "#D0D0D0"


duplication1_color <-
    "#8CB8DC"

duplication2_color <-
    "#E8A4A8"

duplication3_color <-
    "#BCA6D8"

notduplicated_color <-
    "#D8D8D8"


duplication_alpha <-
    0.55

notduplicated_alpha <-
    0.35


# ============================================================
# START PLOT
# ============================================================

p <- ggplot()


# ============================================================
# DUPLICATION 1
# ============================================================

p <- p +

    geom_rect(

        data =
            duplication1,

        aes(

            xmin =
                combined_plot_start,

            xmax =
                combined_plot_end,

            ymin =
                y - 0.38,

            ymax =
                y + 0.38
        ),

        fill =
            duplication1_color,

        alpha =
            duplication_alpha,

        color =
            NA,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# DUPLICATION 2
# ============================================================

p <- p +

    geom_rect(

        data =
            duplication2,

        aes(

            xmin =
                combined_plot_start,

            xmax =
                combined_plot_end,

            ymin =
                y - 0.38,

            ymax =
                y + 0.38
        ),

        fill =
            duplication2_color,

        alpha =
            duplication_alpha,

        color =
            NA,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# DUPLICATION 3
# ============================================================

p <- p +

    geom_rect(

        data =
            duplication3,

        aes(

            xmin =
                combined_plot_start,

            xmax =
                combined_plot_end,

            ymin =
                y - 0.38,

            ymax =
                y + 0.38
        ),

        fill =
            duplication3_color,

        alpha =
            duplication_alpha,

        color =
            NA,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# NOT DUPLICATED
# ============================================================

p <- p +

    geom_rect(

        data =
            notduplicated,

        aes(

            xmin =
                combined_plot_start,

            xmax =
                combined_plot_end,

            ymin =
                y - 0.38,

            ymax =
                y + 0.38
        ),

        fill =
            notduplicated_color,

        alpha =
            notduplicated_alpha,

        color =
            NA,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# BASELINES
# ============================================================

p <- p +

    geom_segment(

        data =
            region_layout,

        aes(

            x =
                combined_start,

            xend =
                combined_end,

            y =
                as.numeric(
                    factor(
                        species,
                        levels =
                            species_levels
                    )
                ),

            yend =
                as.numeric(
                    factor(
                        species,
                        levels =
                            species_levels
                    )
                )
        ),

        color =
            "grey35",

        linewidth =
            0.45,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# OTHER REPEATS
# ============================================================

p <- p +

    geom_rect(

        data =
            other_repeats,

        aes(

            xmin =
                display_start,

            xmax =
                display_end,

            ymin =
                y - 0.10,

            ymax =
                y + 0.10
        ),

        fill =
            other_repeat_color,

        color =
            NA,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# LINE / SINE / DNA / LTR
# ============================================================

p <- p +

    geom_rect(

        data =
            classified_repeats,

        aes(

            xmin =
                display_start,

            xmax =
                display_end,

            ymin =
                y - 0.10,

            ymax =
                y + 0.10,

            fill =
                repeat_class
        ),

        color =
            NA,

        inherit.aes =
            FALSE,

        show.legend =
            TRUE
    )


# ============================================================
# GENE ARROWS
# ============================================================

p <- p +

    geom_gene_arrow(

        data =
            genes,

        aes(

            xmin =
                combined_plot_start,

            xmax =
                combined_plot_end,

            y =
                y,

            fill =
                gene_class,

            forward =
                forward
        ),

        arrowhead_height =
            unit(
                3,
                "mm"
            ),

        arrowhead_width =
            unit(
                1.5,
                "mm"
            ),

        color =
            "grey25",

        linewidth =
            0.25,

        show.legend =
            TRUE
    )


# ============================================================
# LABEL LEADER LINES
# ============================================================

p <- p +

    geom_segment(

        data =
            gene_label_leaders,

        aes(

            x =
                combined_plot_mid,

            xend =
                combined_plot_mid,

            y =
                leader_y_start,

            yend =
                leader_y_end
        ),

        color =
            "grey50",

        linewidth =
            0.25,

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# GENE LABELS
# ============================================================

p <- p +

    geom_text(

        data =
            gene_labels,

        aes(

            x =
                combined_plot_mid,

            y =
                label_y,

            label =
                display_label
        ),

        size =
            2.35,

        fontface =
            "italic",

        color =
            "black",

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# DUPLICATION LABELS
#
# Raised slightly above the three gene-label levels.
# ============================================================

p <- p +

    geom_text(

        data =
            duplication_labels,

        aes(

            x =
                label_x,

            y =
                y + 0.51,

            label =
                duplicate_set
        ),

        size =
            2.25,

        fontface =
            "bold",

        color =
            "black",

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# REGION / CONTIG LABELS
# ============================================================

p <- p +

    geom_text(

        data =
            block_labels,

        aes(

            x =
                block_x,

            y =
                block_y,

            label =
                region
        ),

        size =
            1.9,

        color =
            "grey35",

        inherit.aes =
            FALSE,

        show.legend =
            FALSE
    )


# ============================================================
# X AXIS
# ============================================================

p <- p +

    scale_x_continuous(

        limits =
            c(
                0,
                max_species_span
            ),

        breaks =
            pretty_breaks(
                n =
                    8
            ),

        labels =
            label_number(

                scale =
                    1e-3,

                suffix =
                    " kb",

                accuracy =
                    1
            ),

        expand =
            expansion(

                mult =
                    c(
                        0,
                        0.01
                    )
            )
    )


# ============================================================
# Y AXIS
#
# Explicit requested species order.
# ============================================================

p <- p +

    scale_y_continuous(

        breaks =
            species_labels$y,

        labels =
            species_labels$species,

        expand =
            expansion(

                mult =
                    c(
                        0.08,
                        0.12
                    )
            )
    )


# ============================================================
# SIX-ITEM LEGEND
# ============================================================

legend_colors <- c(

    "Flanking gene" =
        flanking_gene_color,

    "Gene in duplication" =
        duplication_gene_color,

    "LINE" =
        unname(
            repeat_colors[
                "LINE"
            ]
        ),

    "SINE" =
        unname(
            repeat_colors[
                "SINE"
            ]
        ),

    "DNA" =
        unname(
            repeat_colors[
                "DNA"
            ]
        ),

    "LTR" =
        unname(
            repeat_colors[
                "LTR"
            ]
        )
)


p <- p +

    scale_fill_manual(

        values =
            legend_colors,

        breaks =
            c(
                "Flanking gene",
                "Gene in duplication",
                "LINE",
                "SINE",
                "DNA",
                "LTR"
            ),

        labels =
            c(
                "Flanking gene",
                "Gene in duplication",
                "LINE",
                "SINE",
                "DNA",
                "LTR"
            ),

        name =
            NULL,

        drop =
            FALSE
    )


# ============================================================
# TITLES
# ============================================================

p <- p +

    labs(

        title =
            "REST/NOA1 duplicate-region architecture",

        subtitle =
            "Actual genomic lengths with separated loci grouped by species",

        x =
            "Concatenated genomic distance (kb)",

        y =
            NULL
    )


# ============================================================
# THEME
# ============================================================

p <- p +

    theme_minimal(
        base_size =
            11
    ) +

    theme(

        panel.grid.major.y =
            element_blank(),

        panel.grid.minor =
            element_blank(),

        panel.grid.major.x =
            element_line(
                color =
                    "grey92",

                linewidth =
                    0.3
            ),

        axis.text.y =
            element_text(

                face =
                    "italic",

                size =
                    8
            ),

        axis.text.x =
            element_text(
                size =
                    8
            ),

        axis.title.x =
            element_text(
                size =
                    9
            ),

        plot.title =
            element_text(
                face =
                    "bold",

                size =
                    16
            ),

        plot.subtitle =
            element_text(
                size =
                    10
            ),

        legend.position =
            "bottom",

        legend.direction =
            "horizontal",

        legend.box =
            "horizontal",

        legend.text =
            element_text(
                size =
                    8
            ),

        legend.key.width =
            unit(
                1.25,
                "cm"
            ),

        legend.key.height =
            unit(
                0.45,
                "cm"
            ),

        plot.margin =
            margin(
                10,
                15,
                10,
                10
            )
    )


# ============================================================
# LEGEND FORMAT
# ============================================================

p <- p +

    guides(

        fill =
            guide_legend(

                nrow =
                    1,

                byrow =
                    TRUE
            )
    )


# ============================================================
# SAVE
# ============================================================

ggsave(

    filename =
        output_pdf,

    plot =
        p,

    width =
        18,

    height =
        12,

    units =
        "in"
)


ggsave(

    filename =
        output_png,

    plot =
        p,

    width =
        18,

    height =
        12,

    units =
        "in",

    dpi =
        600
)


# ============================================================
# COMPLETION
# ============================================================

cat("\n")
cat("============================================\n")
cat("Plot completed successfully\n")
cat("============================================\n")
cat("\n")

cat(
    "Species represented: ",
    length(
        species_order
    ),
    "\n"
)

cat(
    "Selected genomic regions: ",
    nrow(
        regions
    ),
    "\n"
)

cat(
    "NC_087436.1_A: forced flipped\n"
)

cat(
    "NC_052179.1 / E. asinus: forced flipped\n"
)

cat(
    "JAIOJX010000025.1: T. kanchil\n"
)

cat(
    "Gene labels: automatic 3-level staggering\n"
)

cat("\n")

message(
    "Created: ",
    output_pdf
)

message(
    "Created: ",
    output_png
)
```