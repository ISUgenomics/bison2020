# Get expression estimates for Bison genes


### Align with star
```
ml star;STAR  --runMode genomeGenerate --genomeDir /work/gif/remkv6/Olsen/Bison/39_Expression/ --genomeFastaFiles BuscoFixedChrs.fasta

for f in *_1.fastq.gz; do echo "ml star;STAR --runMode alignReads --outSAMtype BAM SortedByCoordinate --readFilesCommand zcat --genomeDir /work/gif/remkv6/Olsen/Bison/39_Expression/ --outFileNamePrefix  "${f%*_1.fastq.gz}" --readFilesIn  "$f" "${f%*_1.fastq.gz}"_2.fastq.gz";done >AlignStar.sh
```


### Get counts
```
for f in *bam; do echo "ml subread; featureCounts -T 36 -t gene  -g ID -a FinalBisonAnnot.gff3 -o "${f%%.*}"Gene_counts.txt "$f ;done

```


### Make feature table
```
paste <(awk '{print $1,$7}' SRR1659047AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659048AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659049AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659050AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659051AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659052AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659053AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659054AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659055AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659056AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659057AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659058AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659059AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659060AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659061AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659062AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659063AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659064AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659065AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659066AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659067AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659068AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659069AlignedGene_counts.txt) <(awk '{print $1,$7}' SRR1659070AlignedGene_counts.txt)  |awk 'NR>1{print $1,$2,$4,$6,$8,$10,$12,$14,$16,$18,$20,$22,$24,$26,$28,$30,$32,$34,$36,$38,$40,$42,$44,$46,$48}'  |sed 's/Aligned.sortedByCoord.out.bam//g' |tr " " "\t" >FullExpressionTable.tab


awk 'NR==1' FullExpressionTable.tab|tr "\t" "\n"  |awk '{if(NR==1){print $0} else if(NR<25) {print $0"\t0"} else {print $0"\t1"}}'>FullConditionTable.txt

#Get estimate of genes that are not expressed at al.
less FullExpressionTable.tab |awk '{print $1,$2+$3+$4+$5+$6+$7+$8+$9+$10+$11+$12+$13+$14+$15}' |awk '$2<1' >NonExpressedGenes.list

```


### Sample metadata

```
SRR1659047 -- adult female kidney
SRR1659048 -- adult female kidney
SRR1659049 -- adult female kidney
SRR1659050 -- adult female kidney
SRR1659051 -- adult female liver
SRR1659052 -- adult female liver
SRR1659053 -- adult female liver
SRR1659054 -- adult female liver
SRR1659055 -- adult female lung
SRR1659056 -- adult female lung
SRR1659057 -- adult female lung
SRR1659058 -- adult female lung
SRR1659059 -- adult female skeletal muscle
SRR1659060 -- adult female skeletal muscle
SRR1659061 -- adult female skeletal muscle
SRR1659062 -- adult female skeletal muscle
SRR1659063 -- adult female supra-mammary lymph node
SRR1659064 -- adult female supra-mammary lymph node
SRR1659065 -- adult female supra-mammary lymph node
SRR1659066 -- adult female supra-mammary lymph node
SRR1659067 -- adult female spleen
SRR1659068 -- adult female spleen
SRR1659069 -- adult female spleen
SRR1659070 -- adult female spleen
```
## Create deseq tables and condition tables for each comparison
```
less FullExpressionTable.tab |cut -f 1-9 >KidneyToLiver.deseqtable
less FullExpressionTable.tab |cut -f 1-5,10-13>KidneyToLung.deseqtable
less FullExpressionTable.tab |cut -f 1-5,14-17>KidneyToMuscle.deseqtable
less FullExpressionTable.tab |cut -f 1-5,18-21>KidneyToNode.deseqtable
less FullExpressionTable.tab |cut -f 1-5,22-25>KidneyToSpleen.deseqtable
less FullExpressionTable.tab |cut -f 1,6-9,10-13>LiverToLung.deseqtable
less FullExpressionTable.tab |cut -f 1,6-9,14-17>LiverToMuscle.deseqtable
less FullExpressionTable.tab |cut -f 1,6-9,18-21>LiverToNode.deseqtable
less FullExpressionTable.tab |cut -f 1,6-9,22-25>LiverToSpleen.deseqtable
less FullExpressionTable.tab |cut -f 1,10-13,14-17>LungToMuscle.deseqtable
less FullExpressionTable.tab |cut -f 1,10-13,18-21>LungToNode.deseqtable
less FullExpressionTable.tab |cut -f 1,10-13,22-25>LungToSpleen.deseqtable
less FullExpressionTable.tab |cut -f 1,14-17,18-21>MuscleToNode.deseqtable
less FullExpressionTable.tab |cut -f 1,14-17,22-25>MuscleToSpleen.deseqtable
less FullExpressionTable.tab |cut -f 1,18-21,22-25>NodeToSpleen.deseqtable
for f in *deseqtable; do echo "awk 'NR==1' "$f" |tr \"\t\" \"\n\" |awk '{if(NR==1){print \$0} else if(NR<6) {print \$0\"\t0\"} else {print \$0\"\t1\"}}' >${f%.*}.conditiontable"; done
```


### Kidney to liver
```
 ml gcc/7.3.0-xegsmw4; ml r-deseq2/1.24.0-py3-jiqp45b
 R

 library("DESeq2")
 dat<-read.table("KidneyToLiver.deseqtable",header = T,quote = "",row.names = 1)
 dat <- as.matrix(dat)
 condition <- factor(c(rep("Kidney",4),rep("Liver",4)))
 condition=relevel(condition,ref = "Kidney")
 coldata <-read.table("KidneyToLiver.conditiontable",header = T,row.names = 1)
 coldata <- data.frame(row.names=colnames(dat), condition)
 dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
 dds <- DESeq(dds)
 res <- results(dds)
 table(res$padj<0.05)
 res <- res[order(res$padj), ]
 resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
 names(resdata)[1] <- "Gene"
 write.csv(resdata, file="KidneyToLiver.deseqout",quote = FALSE,row.names = F)


 FALSE  TRUE
  5197 12474


```
### Kidney to lung
```
library("DESeq2")
dat<-read.table("KidneyToLung.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Kidney",4),rep("Lung",4)))
condition=relevel(condition,ref = "Kidney")
coldata <-read.table("KidneyToLung.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="KidneyToLung.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 4534 13323


```
### Kidney to muscle
```
library("DESeq2")
dat<-read.table("KidneyToMuscle.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Kidney",4),rep("Muscle",4)))
condition=relevel(condition,ref = "Kidney")
coldata <-read.table("KidneyToMuscle.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="KidneyToMuscle.deseqout",quote = FALSE,row.names = F)


FALSE  TRUE
 4838 12844


```
### Kidney to node
```
library("DESeq2")
dat<-read.table("KidneyToNode.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Kidney",4),rep("Node",4)))
condition=relevel(condition,ref = "Kidney")
coldata <-read.table("KidneyToNode.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="KidneyToNode.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 3849 13714

```
### Kidney to spleen
```
library("DESeq2")
dat<-read.table("KidneyToSpleen.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Kidney",4),rep("Spleen",4)))
condition=relevel(condition,ref = "Kidney")
coldata <-read.table("KidneyToSpleen.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="KidneyToSpleen.deseqout",quote = FALSE,row.names = F)


FALSE  TRUE
 4421 13279


```

### Liver to lung
```

library("DESeq2")
dat<-read.table("LiverToLung.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Liver",4),rep("Lung",4)))
condition=relevel(condition,ref = "Liver")
coldata <-read.table("LiverToLung.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LiverToLung.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 3760 13998


```
### Liver to muscle
```
library("DESeq2")
dat<-read.table("LiverToMuscle.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Liver",4),rep("Muscle",4)))
condition=relevel(condition,ref = "Liver")
coldata <-read.table("LiverToMuscle.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LiverToMuscle.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 4970 12461


```
### Liver to node
```
library("DESeq2")
dat<-read.table("LiverToNode.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Liver",4),rep("Node",4)))
condition=relevel(condition,ref = "Liver")
coldata <-read.table("LiverToNode.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LiverToNode.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 3670 14195


```
### Liver to spleen
```
library("DESeq2")
dat<-read.table("LiverToSpleen.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Liver",4),rep("Spleen",4)))
condition=relevel(condition,ref = "Liver")
coldata <-read.table("LiverToSpleen.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LiverToSpleen.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 4497 12995


```

### Lung to muscle
```
library("DESeq2")
dat<-read.table("LungToMuscle.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Lung",4),rep("Muscle",4)))
condition=relevel(condition,ref = "Lung")
coldata <-read.table("LungToMuscle.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LungToMuscle.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 4465 13306


```
### Lung to node
```
library("DESeq2")
dat<-read.table("LungToNode.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Lung",4),rep("Node",4)))
condition=relevel(condition,ref = "Lung")
coldata <-read.table("LungToNode.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LungToNode.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 5389 12540


```
### Lung to spleen
```
library("DESeq2")
dat<-read.table("LungToSpleen.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Lung",4),rep("Spleen",4)))
condition=relevel(condition,ref = "Lung")
coldata <-read.table("LungToSpleen.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="LungToSpleen.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 5348 12439

```
### Muscle to node
```
library("DESeq2")
dat<-read.table("MuscleToNode.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Muscle",4),rep("Node",4)))
condition=relevel(condition,ref = "Muscle")
coldata <-read.table("MuscleToNode.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="MuscleToNode.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 4203 13652


```
### Muscle to spleen
```
library("DESeq2")
dat<-read.table("MuscleToSpleen.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Muscle",4),rep("Spleen",4)))
condition=relevel(condition,ref = "Muscle")
coldata <-read.table("MuscleToSpleen.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="MuscleToSpleen.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 4118 12683


```

### Node to spleen
```
library("DESeq2")
dat<-read.table("NodeToSpleen.deseqtable",header = T,quote = "",row.names = 1)
dat <- as.matrix(dat)
condition <- factor(c(rep("Node",4),rep("Spleen",4)))
condition=relevel(condition,ref = "Node")
coldata <-read.table("NodeToSpleen.conditiontable",header = T,row.names = 1)
coldata <- data.frame(row.names=colnames(dat), condition)
dds <- DESeqDataSetFromMatrix(countData = dat, colData = coldata,design=~ condition)
dds <- DESeq(dds)
res <- results(dds)
table(res$padj<0.05)
res <- res[order(res$padj), ]
resdata <- merge(as.data.frame(res), as.data.frame(counts(dds, normalized=TRUE)), by="row.names", sort=FALSE)
names(resdata)[1] <- "Gene"
write.csv(resdata, file="NodeToSpleen.deseqout",quote = FALSE,row.names = F)

FALSE  TRUE
 5916 11964


```


Get log fold change and gene for each deseqout file
```
for f in *deseqout; do sed 's/,/ / g' $f|awk '$7<.05{print $1,$3}' |sort -k1,1V >${f%.*}LogFold; done
```
