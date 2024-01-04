# Enrichments for gene modules


### Get input files
```
/work/gif3/masonbrink/Olsen/01_Bison/03_GeneEnrichmentModules

cp /work/gif/remkv6/Olsen/Bison/44_GetOrthoAnnots/AllgenesIncludedGosForClustering.tab .
grep "Bis" AllgenesIncludedGosForClustering.tab |grep -v "N/A" >BisGos.tab

wget https://purl.obolibrary.org/obo/go/go-basic.obo
grep -w -A 1 "id:" go-basic.obo |grep -w -v "\-\-" |sed 's/:/\t/1' |cut -f 2- |tr "\n" "\t" |sed 's/GO:/\nGO:/g' |awk 'NR>1' |sed 's/\t//2' |sed 's/ $//g' |sed 's/ //1' |sed 's/ /_/g' >GOTerm2Definition.tab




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
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_black_list" )
ggsave("module_black_listDotplot.pdf")

d <- read.csv("module_blue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_blue_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_blue_list" )
ggsave("module_blue_listDotplot.pdf")

d <- read.csv("module_brown_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_brown_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_brown_list" )
ggsave("module_brown_listDotplot.pdf")

d <- read.csv("module_cyan_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_cyan_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_cyan_list" )
ggsave("module_cyan_listDotplot.pdf")

d <- read.csv("module_darkgreen_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkgreen_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkgreen_list" )
ggsave("module_darkgreen_listDotplot.pdf")

d <- read.csv("module_darkgrey_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkgrey_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkgrey_list" )
ggsave("module_darkgrey_listDotplot.pdf")

d <- read.csv("module_darkred_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkred_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkred_list" )
ggsave("module_darkred_listDotplot.pdf")

d <- read.csv("module_darkturquoise_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_darkturquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_darkturquoise_list" )
ggsave("module_darkturquoise_listDotplot.pdf")

d <- read.csv("module_green_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_green_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_green_list" )
ggsave("module_green_listDotplot.pdf")

d <- read.csv("module_greenyellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_greenyellow_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_greenyellow_list" )
ggsave("module_greenyellow_listDotplot.pdf")

d <- read.csv("module_grey60_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_grey60_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_grey60_list" )
ggsave("module_grey60_listDotplot.pdf")

d <- read.csv("module_lightcyan_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_lightcyan_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_lightcyan_list" )
ggsave("module_lightcyan_listDotplot.pdf")

d <- read.csv("module_lightgreen_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_lightgreen_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_lightgreen_list" )
ggsave("module_lightgreen_listDotplot.pdf")

d <- read.csv("module_lightyellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_lightyellow_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_lightyellow_list" )
ggsave("module_lightyellow_listDotplot.pdf")

d <- read.csv("module_magenta_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_magenta_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_magenta_list" )
ggsave("module_magenta_listDotplot.pdf")

d <- read.csv("module_midnightblue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_midnightblue_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_midnightblue_list" )
ggsave("module_midnightblue_listDotplot.pdf")

d <- read.csv("module_orange_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_orange_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_orange_list" )
ggsave("module_orange_listDotplot.pdf")

d <- read.csv("module_pink_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_pink_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_pink_list" )
ggsave("module_pink_listDotplot.pdf")

d <- read.csv("module_purple_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_purple_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_purple_list" )
ggsave("module_purple_listDotplot.pdf")


d <- read.csv("module_red_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_red_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_red_list" )
ggsave("module_red_listDotplot.pdf")

d <- read.csv("module_royalblue_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_royalblue_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_royalblue_list" )
ggsave("module_royalblue_listDotplot.pdf")

d <- read.csv("module_salmon_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_salmon_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_salmon_list" )
ggsave("module_salmon_listDotplot.pdf")

d <- read.csv("module_tan_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_tan_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_tan_list" )
ggsave("module_tan_listDotplot.pdf")

d <- read.csv("module_turquoise_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_turquoise_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_turquoise_list" )
ggsave("module_turquoise_listDotplot.pdf")

d <- read.csv("module_yellow_list.txt")
gene <-d[,1]
Term2Gene <- read.table("BisGos.tab")
Term2Name <- read.table("GOTerm2Definition.tab")
enricherGO <- enricher(gene,pvalueCutoff = 0.05, pAdjustMethod = "BH", TERM2GENE=Term2Gene, TERM2NAME=Term2Name)
write.csv(enricherGO, file="module_yellow_list.tab",quote = FALSE,row.names = F)
dotplot(enricherGO, showCategory=30, font.size=8)  + ggtitle("module_yellow_list" )
ggsave("module_yellow_listDotplot.pdf")
