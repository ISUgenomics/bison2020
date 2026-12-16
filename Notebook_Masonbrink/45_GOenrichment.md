# Enrichments for gene modules


### Get input files
```
/work/gif3/masonbrink/Olsen/01_Bison/03_GeneEnrichmentModules

cp /work/gif/remkv6/Olsen/Bison/44_GetOrthoAnnots/AllgenesIncludedGosForClustering.tab .



grep "Bis" AllgenesIncludedGosForClustering.tab |grep -v "N/A" >BisGos.tab

example of BisGos.tab
```
GO:0005506      Bisbis_mRNA19527
GO:0005789      Bisbis_mRNA19527
GO:0006704      Bisbis_mRNA19527
GO:0008202      Bisbis_mRNA19527
GO:0020037      Bisbis_mRNA19527
GO:0042446      Bisbis_mRNA19527
GO:0042448      Bisbis_mRNA19527
GO:0047442      Bisbis_mRNA19527
GO:0005506      Bisbis_mRNA19766
GO:0005789      Bisbis_mRNA19766
Continued...
```

wget https://purl.obolibrary.org/obo/go/go-basic.obo
grep -w -A 1 "id:" go-basic.obo |grep -w -v "\-\-" |sed 's/:/\t/1' |cut -f 2- |tr "\n" "\t" |sed 's/GO:/\nGO:/g' |awk 'NR>1' |sed 's/\t//2' |sed 's/ $//g' |sed 's/ //1' |sed 's/ /_/g' >GOTerm2Definition.tab

example of GOTerm2Definition.tab
```
GO:0000001      mitochondrion_inheritance
GO:0000002      mitochondrial_genome_maintenance
GO:0000003      reproduction
GO:0000005      obsolete_ribosomal_chaperone_activity
GO:0000006      high-affinity_zinc_transmembrane_transporter_activity
GO:0000007      low-affinity_zinc_ion_transmembrane_transporter_activity
GO:0000008      obsolete_thioredoxin
GO:0000009      alpha-1,6-mannosyltransferase_activity
GO:0000010      trans-hexaprenyltranstransferase_activity
GO:0000011      vacuole_inheritance
GO:0000012      single_strand_break_repair
GO:0000014      single-stranded_DNA_endodeoxyribonuclease_activity
GO:0000015      phosphopyruvate_hydratase_complex
GO:0000016      lactase_activity
GO:0000017      alpha-glucoside_transport
GO:0000018      regulation_of_DNA_recombination
GO:0000019      regulation_of_mitotic_recombination
GO:0000020      obsolete_negative_regulation_of_recombination_within_rDNA_repeats
GO:0000022      mitotic_spindle_elongation
GO:0000023      maltose_metabolic_process
GO:0000024      maltose_biosynthetic_process
GO:0000025      maltose_catabolic_process
GO:0000026      alpha-1,2-mannosyltransferase_activity
GO:0000027      ribosomal_large_subunit_assembly
GO:0000028      ribosomal_small_subunit_assembly
Continued...
```


```

### Make scripts
```
for f in *txt; do printf "\nd <- read.csv(\""$f"\")\ngene <-d[,1]\nTerm2Gene <- read.table(\"BisGos.tab\")\nTerm2Name <- read.table(\"GOTerm2Definition.tab\")\nenricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = \"BH\", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)\nwrite.csv(enricherGO, file=\""${f%.*}".tab\",quote = FALSE,row.names = F)\ndotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle(\""${f%.*}"\" )\nggsave(\""${f%.*}"Dotplot.pdf\")\n"; done >clusterprofiler_scripts

```

### clusterprofiler scripts
```
ml r-covr/3.6.1-py310-r42-c64wqq2

library(meshes)
library(clusterProfiler)
library(enrichplot)
library(ggplot2)
library(DOSE)




d <- read.csv("module_black_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_black_list.tab",quote = FALSE,row.names = F)
p <- dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_black_list") + theme(axis.text.y = element_text(size = 6))
ggsave("module_black_listDotplot.pdf")

d <- read.csv("module_blue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_blue_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_blue_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_blue_listDotplot.pdf")

d <- read.csv("module_brown_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_brown_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_brown_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_brown_listDotplot.pdf")

d <- read.csv("module_cyan_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_cyan_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_cyan_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_cyan_listDotplot.pdf")

d <- read.csv("module_darkgreen_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkgreen_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkgreen_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_darkgreen_listDotplot.pdf")

d <- read.csv("module_darkgrey_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkgrey_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkgrey_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_darkgrey_listDotplot.pdf")

d <- read.csv("module_darkred_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkred_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkred_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_darkred_listDotplot.pdf")

d <- read.csv("module_darkturquoise_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkturquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkturquoise_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_darkturquoise_listDotplot.pdf")

d <- read.csv("module_green_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_green_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_green_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_green_listDotplot.pdf")

d <- read.csv("module_greenyellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_greenyellow_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_greenyellow_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_greenyellow_listDotplot.pdf")

d <- read.csv("module_grey60_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_grey60_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_grey60_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_grey60_listDotplot.pdf")

d <- read.csv("module_lightcyan_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_lightcyan_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_lightcyan_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_lightcyan_listDotplot.pdf")

d <- read.csv("module_lightgreen_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_lightgreen_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_lightgreen_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_lightgreen_listDotplot.pdf")

d <- read.csv("module_lightyellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_lightyellow_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_lightyellow_list" ) + theme(axis.text.y = element_text(size = 5))
ggsave("module_lightyellow_listDotplot.pdf")

d <- read.csv("module_magenta_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_magenta_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_magenta_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_magenta_listDotplot.pdf")

d <- read.csv("module_midnightblue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_midnightblue_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_midnightblue_list" ) + theme(axis.text.y = element_text(size = 5))
ggsave("module_midnightblue_listDotplot.pdf")

d <- read.csv("module_orange_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_orange_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_orange_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_orange_listDotplot.pdf")

d <- read.csv("module_pink_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_pink_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_pink_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_pink_listDotplot.pdf")

d <- read.csv("module_purple_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_purple_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_purple_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_purple_listDotplot.pdf")


d <- read.csv("module_red_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_red_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_red_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_red_listDotplot.pdf")

d <- read.csv("module_royalblue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_royalblue_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_royalblue_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_royalblue_listDotplot.pdf")

d <- read.csv("module_salmon_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_salmon_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_salmon_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_salmon_listDotplot.pdf")

d <- read.csv("module_tan_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_tan_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_tan_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_tan_listDotplot.pdf")

d <- read.csv("module_turquoise_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_turquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_turquoise_list" ) + theme(axis.text.y = element_text(size = 5))
ggsave("module_turquoise_listDotplot.pdf")

d <- read.csv("module_yellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_yellow_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_yellow_list" ) + theme(axis.text.y = element_text(size = 6))
ggsave("module_yellow_listDotplot.pdf")
```

# Fix Overlapping text for publication
```

ml micromamba; ml r-covr/3.6.1-py310-r42-c64wqq2
micromamba activate clusterprofiler

library(clusterProfiler)
library(enrichplot)
library(ggplot2)
library(DOSE)

d <- read.csv("module_turquoise_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_turquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=10, font.size=10)  + theme(axis.text.y = element_text(size = 10))
scale_y_discrete(expand = expansion(add = c(0.5, 0.5)))
ggsave("module_turquoise_listDotplot.pdf", width = 7, height = 8)

d <- read.csv("module_midnightblue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_turquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=10, font.size=10)  + theme(axis.text.y = element_text(size = 10))
scale_y_discrete(expand = expansion(add = c(0.5, 0.5)))
ggsave("module_midnightblue_listDotplot.pdf", width = 7, height = 8)

d <- read.csv("module_lightyellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_turquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=10, font.size=10)  + theme(axis.text.y = element_text(size = 10))
scale_y_discrete(expand = expansion(add = c(0.5, 0.5)))
ggsave("module_lightyellow_listDotplot.pdf", width = 7, height = 8)
```




### Revision from editor
```Rscript#!/usr/bin/env Rscript

suppressPackageStartupMessages({
    library(clusterProfiler)
    library(enrichplot)
    library(ggplot2)
    library(DOSE)
    library(patchwork)
    library(stringr)
})


# ============================================================
# Annotation files
# ============================================================

Term2Gene <- read.table(
    "BisGos.tab",
    header = FALSE,
    stringsAsFactors = FALSE
)

Term2Name <- read.table(
    "GOTerm2Definition.tab",
    header = FALSE,
    stringsAsFactors = FALSE
)


# ============================================================
# Function to perform GO enrichment
# ============================================================

run_GO <- function(input_file, output_file) {

    d <- read.csv(
        input_file,
        stringsAsFactors = FALSE
    )

    gene <- d[, 1]

    ego <- enricher(
        gene,
        pvalueCutoff = 0.05,
        pAdjustMethod = "BH",
        TERM2GENE = Term2Gene,
        TERM2NAME = Term2Name
    )

    write.csv(
        as.data.frame(ego),
        file = output_file,
        quote = FALSE,
        row.names = FALSE
    )

    return(ego)
}


# ============================================================
# Run enrichment analyses
# ============================================================

turquoise <- run_GO(
    "module_turquoise_list.txt",
    "module_turquoise_list.tab"
)

midnightblue <- run_GO(
    "module_midnightblue_list.txt",
    "module_midnightblue_list.tab"
)

lightyellow <- run_GO(
    "module_lightyellow_list.txt",
    "module_lightyellow_list.tab"
)


# ============================================================
# Function to generate GO dot plots
# ============================================================

make_GO_plot <- function(ego, title) {

    p <- dotplot(
        ego,
        showCategory = 10,
        font.size = 11
    ) +

        # ----------------------------------------------------
        # GO term formatting
        #
        # Replace underscores with spaces and wrap long
        # GO definitions.
        # ----------------------------------------------------

        scale_y_discrete(
            labels = function(x) {

                x <- gsub("_", " ", x)

                stringr::str_wrap(
                    x,
                    width = 35
                )
            },

            expand = expansion(
                add = c(0.5, 0.5)
            )
        ) +

        # ----------------------------------------------------
        # Plot title
        # ----------------------------------------------------

        labs(
            title = title
        ) +

        # ----------------------------------------------------
        # Theme
        # ----------------------------------------------------

        theme_bw(
            base_size = 11
        ) +

        theme(

            # ------------------------------------------------
            # GO definition text
            #
            # Reduced from 10 pt to 8 pt so that the
            # three panels fit comfortably within 6 x 8 in.
            # ------------------------------------------------

            axis.text.y = element_text(
                size = 8,
                lineheight = 0.85
            ),

            # ------------------------------------------------
            # GeneRatio axis numbers
            # ------------------------------------------------

            axis.text.x = element_text(
                size = 10
            ),

            # ------------------------------------------------
            # GeneRatio axis title
            # ------------------------------------------------

            axis.title.x = element_text(
                size = 11
            ),

            axis.title.y = element_blank(),

            # ------------------------------------------------
            # Module title
            # ------------------------------------------------

            plot.title = element_text(
                size = 14,
                face = "bold",
                hjust = 0
            ),

            # ------------------------------------------------
            # A/B/C panel labels
            # ------------------------------------------------

            plot.tag = element_text(
                size = 14,
                face = "bold"
            ),

            # ------------------------------------------------
            # clusterProfiler default-style legends
            # ------------------------------------------------

            legend.position = "right",

            legend.title = element_text(
                size = 10
            ),

            legend.text = element_text(
                size = 9
            ),

            # ------------------------------------------------
            # Plot margins
            #
            # Keep margins relatively tight to maximize the
            # usable plotting area.
            # ------------------------------------------------

            plot.margin = margin(
                t = 4,
                r = 4,
                b = 4,
                l = 4
            )
        )

    return(p)
}


# ============================================================
# Generate plots
# ============================================================

p1 <- make_GO_plot(
    turquoise,
    "Turquoise"
)

p2 <- make_GO_plot(
    midnightblue,
    "Midnight blue"
)

p3 <- make_GO_plot(
    lightyellow,
    "Light yellow"
)


# ============================================================
# Display individual plots
# ============================================================

print(p1)
print(p2)
print(p3)


# ============================================================
# Save individual plots
#
# 8 inches / 3 panels = approximately 2.67 inches per panel.
#
# These individual files are therefore saved at the same
# approximate dimensions they occupy in the combined figure.
# ============================================================

ggsave(
    "module_turquoise_listDotplot.pdf",
    plot = p1,
    width = 6,
    height = 2.67,
    units = "in"
)

ggsave(
    "module_midnightblue_listDotplot.pdf",
    plot = p2,
    width = 6,
    height = 2.67,
    units = "in"
)

ggsave(
    "module_lightyellow_listDotplot.pdf",
    plot = p3,
    width = 6,
    height = 2.67,
    units = "in"
)


# ============================================================
# Combine all three plots vertically
#
# A = Turquoise
# B = Midnight blue
# C = Light yellow
#
# The final figure is constrained to:
#
# 6 inches wide
# 8 inches tall
# ============================================================

combined <- (
    p1 /
    p2 /
    p3
) +
    plot_annotation(
        tag_levels = "A"
    )


# ============================================================
# Display combined figure
# ============================================================

print(combined)


# ============================================================
# Save final combined vector PDF
#
# FINAL SIZE = 6 x 8 inches
# ============================================================

ggsave(
    "GO_enrichment_combined_6x8.pdf",
    plot = combined,
    width = 6,
    height = 9,
    units = "in",
    limitsize = FALSE
)


# ============================================================
# Save final high-resolution TIFF
#
# FINAL SIZE = 6 x 8 inches
# RESOLUTION = 600 dpi
#
# Pixel dimensions:
# 3600 x 4800 pixels
# ============================================================

ggsave(
    "GO_enrichment_combined_6x8.tiff",
    plot = combined,
    width = 6,
    height = 9,
    units = "in",
    dpi = 600,
    compression = "lzw",
    limitsize = FALSE
)