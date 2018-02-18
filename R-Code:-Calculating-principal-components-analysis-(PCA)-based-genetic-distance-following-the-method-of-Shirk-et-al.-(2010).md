#############################################################################################
##  INPUT DATA FILE PARAMETERS:  The first column should contain individual ID's.          ##  
##  The second column can contain population identifiers (optional). Each subsequent       ##
##  column represents a locus (a single locus occupies two consecutive columns for diploid ##
##  organisms). Allelic data for a given sample is entered in a single row following the   ##
##  individual ID. The ADEGENET package accepts GENEPOP, STRUCTURE, GENETIX, or FSTAT file ##
##  formats. We used the Export Data function in GenAlEx 6.5 (Peakall and Smouse 2012) to  ##
##  convert our input .csv file to STRUCTURE format; the output file must then be appended ##
##  with ".str".		        						   ##
#############################################################################################

## Set working directory.
setwd("C:/Path/to/my/data")

library(ecodist)
library(adegenet)

## Convert microsatellite (MSAT) data to a matrix of allele frequencies.
alleles <- import2genind("MSAT_data.str",quiet=T)@tab 
write.csv(alleles,"alleles.csv")

## Generate PCA-based pairwise genetic distance matrix.
pca <- princomp(alleles,cor=F)
pca_1 <- predict(pca)[,1]  	# Eigenvector of the first pc axis
pca_1dist <- distance(pca_1, method="euclidean")
GD <- as.dist(pca_1dist)
GD.mat <- as.matrix(GD)

## Label and export PCA-based genetic distance matrix.
data <- read.csv("MSAT_data.csv")
rownames(GD.mat) <- colnames(GD.mat) <- as.character(data[,1])
write.csv(GD.mat,"PCA_GD.csv")
