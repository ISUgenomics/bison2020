    suppressMessages( library( DESeq2 ) )
    suppressMessages( library( tidyverse ) )
    suppressMessages( library(WGCNA) )

    enableWGCNAThreads()

    ## Allowing parallel execution with up to 11 working processes.

    count_data <- readxl::read_excel("bison_tissues_count.xlsx")
    count_data %>% dplyr::select(1:4) %>% head(2)

    ## # A tibble: 2 × 4
    ##   tx_id         AdultFemaleKidneySRR1659047 AdultFemaleKidneySRR1659048 AdultFemaleKidneySRR1659049
    ##   <chr>                               <dbl>                       <dbl>                       <dbl>
    ## 1 Bisbis_mRNA1                           15                          20                          28
    ## 2 Bisbis_mRNA10                        1855                        1921                        1801

### Creating barplot with ggplot

    count_data_molten <- reshape2::melt( count_data, value.name = "value")

    ## Using tx_id as id variables

    # count_data_molten$variable <- str_extract(count_data_molten$variable, "(?<=AdultFemale)(.*?)(?=SRR)")
    count_data_molten %>% head

    ##              tx_id                    variable value
    ## 1     Bisbis_mRNA1 AdultFemaleKidneySRR1659047    15
    ## 2    Bisbis_mRNA10 AdultFemaleKidneySRR1659047  1855
    ## 3   Bisbis_mRNA100 AdultFemaleKidneySRR1659047     0
    ## 4  Bisbis_mRNA1000 AdultFemaleKidneySRR1659047  1297
    ## 5 Bisbis_mRNA10000 AdultFemaleKidneySRR1659047    16
    ## 6 Bisbis_mRNA10001 AdultFemaleKidneySRR1659047     4

    # labels = c("Kidney", "Liver", "Lung", "Muscle", "Spleen", "Lymph")

    ggplot(count_data_molten %>%
      group_by(variable) %>%
      summarize_at("value", sum, na.rm=T),
      aes( variable, value , fill=variable)) +
      geom_bar(stat="identity", na.rm=TRUE) +
      geom_hline(yintercept = 20000000) +
      theme(legend.position = "none",
            axis.text.x = element_text(angle = 90, vjust = 0.5, hjust=1)) 

![](wgcna_network_analysis_files/figure-markdown_strict/unnamed-chunk-5-1.png)

Converting count\_data tibble to count\_matrix

    count_matrix <- count_data %>% as.data.frame()
    rownames( count_matrix ) <- count_matrix$tx_id
    count_matrix$tx_id <- NULL
    count_matrix <- as.matrix( count_matrix )

    samples <- colnames( count_matrix )
    # Extract the string between "Adult" and "SRR" from each sample name
    tissue_types <- str_extract(samples, "(?<=AdultFemale)(.*?)(?=SRR)")

    col_data <- data.frame( sample = samples, tissue = tissue_types )
    rownames( col_data ) <- col_data$sample
    # Renaming
    col_data$tissue <- recode(col_data$tissue, 
                              "SkeletalMuscle" = "Muscle", 
                              "SupramammaryLymphNode" = "LymphNode"
                              )
    col_data %>% 
      print.data.frame()

    ##                                                                                sample    tissue
    ## AdultFemaleKidneySRR1659047                               AdultFemaleKidneySRR1659047    Kidney
    ## AdultFemaleKidneySRR1659048                               AdultFemaleKidneySRR1659048    Kidney
    ## AdultFemaleKidneySRR1659049                               AdultFemaleKidneySRR1659049    Kidney
    ## AdultFemaleKidneySRR1659050                               AdultFemaleKidneySRR1659050    Kidney
    ## AdultFemaleLiverSRR1659051                                 AdultFemaleLiverSRR1659051     Liver
    ## AdultFemaleLiverSRR1659052                                 AdultFemaleLiverSRR1659052     Liver
    ## AdultFemaleLiverSRR1659053                                 AdultFemaleLiverSRR1659053     Liver
    ## AdultFemaleLiverSRR1659054                                 AdultFemaleLiverSRR1659054     Liver
    ## AdultFemaleLungSRR1659055                                   AdultFemaleLungSRR1659055      Lung
    ## AdultFemaleLungSRR1659056                                   AdultFemaleLungSRR1659056      Lung
    ## AdultFemaleLungSRR1659057                                   AdultFemaleLungSRR1659057      Lung
    ## AdultFemaleLungSRR1659058                                   AdultFemaleLungSRR1659058      Lung
    ## AdultFemaleSkeletalMuscleSRR1659059               AdultFemaleSkeletalMuscleSRR1659059    Muscle
    ## AdultFemaleSkeletalMuscleSRR1659060               AdultFemaleSkeletalMuscleSRR1659060    Muscle
    ## AdultFemaleSkeletalMuscleSRR1659061               AdultFemaleSkeletalMuscleSRR1659061    Muscle
    ## AdultFemaleSkeletalMuscleSRR1659062               AdultFemaleSkeletalMuscleSRR1659062    Muscle
    ## AdultFemaleSupramammaryLymphNodeSRR1659063 AdultFemaleSupramammaryLymphNodeSRR1659063 LymphNode
    ## AdultFemaleSupramammaryLymphNodeSRR1659064 AdultFemaleSupramammaryLymphNodeSRR1659064 LymphNode
    ## AdultFemaleSupramammaryLymphNodeSRR1659065 AdultFemaleSupramammaryLymphNodeSRR1659065 LymphNode
    ## AdultFemaleSupramammaryLymphNodeSRR1659066 AdultFemaleSupramammaryLymphNodeSRR1659066 LymphNode
    ## AdultFemaleSpleenSRR1659067                               AdultFemaleSpleenSRR1659067    Spleen
    ## AdultFemaleSpleenSRR1659068                               AdultFemaleSpleenSRR1659068    Spleen
    ## AdultFemaleSpleenSRR1659069                               AdultFemaleSpleenSRR1659069    Spleen
    ## AdultFemaleSpleenSRR1659070                               AdultFemaleSpleenSRR1659070    Spleen

    dds <- DESeqDataSetFromMatrix( countData = count_matrix,
                                    colData = col_data, design = ~ tissue )

    ## converting counts to integer mode

    ## Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in design formula are
    ## characters, converting to factors

    dds <- estimateSizeFactors(dds)

    # Exploratory analysis and visualization
    # Pre-filtering the dataset
    nrow(dds)

    ## [1] 22282

    dds <- dds[ rowSums(counts(dds)) > 10, ]
    nrow(dds)

    ## [1] 21488

    # Perform the rlog transformation
    rld <- rlog( dds )
    # Extract the transformed values
    rlog_counts <- assay(rld)

# Plot PCA

    plotPCA( rld, intgroup = "tissue" ) +
      ggrepel::geom_label_repel( label = col_data$tissue, size = 3, max.overlaps = 40 )

![](wgcna_network_analysis_files/figure-markdown_strict/unnamed-chunk-13-1.png)

    colnames( rlog_counts ) <- c(rep(paste0("Kidney", 1:4)), rep(paste0("Liver", 1:4)), rep(paste0("Lung", 1:4)), rep(paste0("SkeletalMuscle", 1:4)), rep(paste0("LymphNode", 1:4)), rep(paste0("Spleen", 1:4)))
    rlog_counts %>% head

    ##                    Kidney1    Kidney2    Kidney3    Kidney4    Liver1    Liver2    Liver3    Liver4
    ## Bisbis_mRNA1      3.812250  4.1391162  4.4998630  4.5450728  1.550799  3.593218  3.276642  2.523437
    ## Bisbis_mRNA10    10.835392 10.8995495 10.8315150 10.8699160 11.282779 11.299705 11.361940 11.312702
    ## Bisbis_mRNA100   -1.508291 -0.6148090 -0.6150589 -0.3621767 -1.373629 -1.365393 -1.365389 -1.372778
    ## Bisbis_mRNA1000  10.401903 10.3908273 10.3727335 10.2992098 11.788384 11.846702 11.798977 11.808846
    ## Bisbis_mRNA10000  4.317838  4.5071891  4.6498913  4.4795917  4.366315  4.299216  3.628780  4.689458
    ## Bisbis_mRNA10001  2.256422  0.8820293  1.7826470  2.2548203  3.758519  3.600688  4.027126  2.148804
    ##                      Lung1     Lung2     Lung3      Lung4 SkeletalMuscle1 SkeletalMuscle2
    ## Bisbis_mRNA1      7.024252  6.727189  7.001924  6.8496731        3.057009        1.568612
    ## Bisbis_mRNA10    11.334109 11.393348 11.323457 11.3061422       11.136714       11.137453
    ## Bisbis_mRNA100   -1.535007 -1.527262 -1.526551 -0.6852244       -1.371883       -1.365328
    ## Bisbis_mRNA1000  10.864855 10.903174 10.862796 10.8667776       10.649659       10.764660
    ## Bisbis_mRNA10000  7.367187  7.397488  7.356746  7.3522742        3.608316        4.193560
    ## Bisbis_mRNA10001  2.765235  2.196904  2.536069  2.1705289        3.069709        3.242201
    ##                  SkeletalMuscle3 SkeletalMuscle4 LymphNode1 LymphNode2 LymphNode3 LymphNode4   Spleen1
    ## Bisbis_mRNA1            2.548618       3.4281163   4.031708   4.294086   4.295654   3.808669  3.331944
    ## Bisbis_mRNA10          11.128150      11.1033680  10.992731  11.039149  10.990250  10.944752 10.800447
    ## Bisbis_mRNA100         -1.364644      -0.3255545  -1.611348  -1.609944  -1.609854  -1.611703 -1.470884
    ## Bisbis_mRNA1000        10.770433      10.7501127  10.365978  10.380423  10.338469  10.306362 11.008710
    ## Bisbis_mRNA10000        3.948595       3.4145601   5.786706   5.858150   5.988264   5.879386  5.921638
    ## Bisbis_mRNA10001        3.603524       2.1564517   3.443342   3.619500   3.985242   3.691894  2.991328
    ##                    Spleen2    Spleen3   Spleen4
    ## Bisbis_mRNA1      2.253900  1.3640162  2.723423
    ## Bisbis_mRNA10    10.800447 10.8007535 10.832738
    ## Bisbis_mRNA100   -1.461374 -1.4619985 -1.470187
    ## Bisbis_mRNA1000  11.127954 11.1304581 11.030496
    ## Bisbis_mRNA10000  5.961044  5.7589779  5.973424
    ## Bisbis_mRNA10001  3.025308  0.9479763  2.993817

    # 1. Data Preprocessing (assuming data is already normalized)
    datExpr <- rlog_counts

    # 2. Sample Clustering
    sampleTree <- hclust(dist(datExpr), method = "average")
    plot(sampleTree, main = "Sample clustering")

![](wgcna_network_analysis_files/figure-markdown_strict/unnamed-chunk-15-1.png)

Remove outliers if any (based on the clustering result)

    determineSoftPowerWGCNA <- function(data1, outFile, propGenes=1){
            
            options(stringsAsFactors = FALSE)
            
            # Remove bad genes (missing values, ...)
            nGenesInput <- dim(data1)[1]
            data1 <- data1[goodSamplesGenes(datExpr=t(data1))$goodGenes, ]
            nGenesGood <- dim(data1)[1]
            nGenesRemoved <- nGenesInput - nGenesGood
            message(paste(nGenesRemoved, " genes filtered from dataset"))
            propGenes <- round(propGenes * dim(data1)[1])
            
            # Filter genes based in variance
            keepGenesExpr1 <- rank(-rowVars(data1)) <= propGenes
            data1 <- data1[keepGenesExpr1, ]
            genesRetained <- dim(data1)[1]
            message(paste(genesRetained, " genes retained in dataset"))
            
            # plot powers to work out soft-power 
            # Choose a set of soft-thresholding powers
            powers <- c(c(1:10), seq(from = 12, to=20, by=2))
            
            # Call the network topology analysis function
            sft <- pickSoftThreshold(t(data1), powerVector=powers, verbose=5)
            print( sft$fitIndices )
            # Plot the results:
            png(outFile, width=180, height=125, units="mm", res=150)
            par(mfrow = c(1,2))
            cex1 <- 0.9
            
            # Scale-free topology fit index as a function of the soft-thresholding power
            plot(sft$fitIndices[,1],
                 -sign(sft$fitIndices[,3])*sft$fitIndices[,2],
                 xlab="Soft Threshold (power)",
                 ylab="Scale Free Topology Model Fit,signed R^2",
                 type="n", main = paste("Scale independence"))
            
            text(sft$fitIndices[,1], -sign(sft$fitIndices[,3])*sft$fitIndices[,2],
                 labels=powers, cex=cex1, col="red")
            
            # this line corresponds to using an R^2 cut-off of h
            abline(h=0.80, col="red")
            
            # Mean connectivity as a function of the soft-thresholding power
            plot(sft$fitIndices[,1], sft$fitIndices[,5],
                 xlab="Soft Threshold (power)",
                 ylab="Mean Connectivity", type="n",
                 main = paste("Mean connectivity"))
            
            text(sft$fitIndices[,1], sft$fitIndices[,5], 
                 labels=powers, cex=cex1, col="red")
            
            dev.off()
    }

    enableWGCNAThreads()

    ## Allowing parallel execution with up to 11 working processes.

    net <- runWGCNA(data1=datExpr, propGenes=1, softPower=16, signedNetwork=T)

    ##  Flagging genes and samples with too many missing values...
    ##   ..step 1

    ## 0  genes filtered from dataset

    ## 21488  genes retained in dataset

    ## ..connectivity..
    ## ..matrix multiplication (system BLAS)..
    ## ..normalization..
    ## ..done.

Plot modules

    knitr::include_graphics("./plots/modClusterPlot_root_sft16_signTrue.pdf")

[](plots/modClusterPlot_root_sft16_signTrue.pdf)

    e1 <- calculateModuleEigengenes(referenceDataset=net, split=1)

    ##  ..done.
    ##  ..done.
    ##  ..done.
    ##  ..done.

    dim( e1 )

    ## [1] 24 64

    groups <- gsub( '.{1}$', '', x=rownames(e1) )
    groups <- t( data.frame(strsplit(groups, split=".", fixed=TRUE)) )
    colnames(groups) <- c( "Tissue" )
    # groups[ ,1] <- gsub('X', '', groups[ ,1])
    rownames( groups ) <- NULL
    e1 <- cbind(e1, groups)

    melted <- reshape2::melt( data=e1, id.vars=c("Tissue") )
    # melted$Oxygen <- gsub(pattern="pc", replacement="", melted$Oxygen)
    melted <- melted[ order( as.numeric(melted$Tissue) ),  ]

    ## Warning in eval(quote(list(...)), env): NAs introduced by coercion

    melted$variable <- gsub( "ME", "", melted$variable )

    labels = c("Kidney", "Liver", "Lung", "Muscle", "Spleen", "Lymph")
    ggplot(data=melted[1:368,], aes(y=value, x=Tissue, colour = Tissue)) +
      geom_boxplot() +
      geom_point() +
      theme_grey( base_size = 9 ) +
      facet_wrap( .~variable ) +
      theme_bw() +
      theme( legend.position = "None", axis.text.x = element_text(angle = 90, hjust = 1) ) +
      scale_x_discrete( breaks = unique(melted$Tissue), labels = labels )

![](wgcna_network_analysis_files/figure-markdown_strict/unnamed-chunk-26-1.png)

    ggplot(data=melted[769:1536,], aes(y=value, x=Tissue, colour = Tissue)) +
      geom_boxplot() +
      geom_point() +
      theme_grey( base_size = 9 ) +
      facet_wrap( .~variable ) +
      theme_bw() +
      theme( legend.position = "None", axis.text.x = element_text(angle = 90, hjust = 1) ) +
      scale_x_discrete( breaks = unique(melted$Tissue), labels = labels )

![](wgcna_network_analysis_files/figure-markdown_strict/unnamed-chunk-27-1.png)
