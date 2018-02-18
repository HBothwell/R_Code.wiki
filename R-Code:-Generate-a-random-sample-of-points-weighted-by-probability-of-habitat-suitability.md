### This code can also be used to generate a sample weighted by population density or other metric of interest. Code adapted from John Baumgartner (John.Baumgartner@mq.edu.au).

## Set working directory.
setwd("C:/Path/to/my/data")

## Load libraries
library(raster)

library(rgdal)

## Read in raster of probability of habitat suitability, population density, etc.
r <- raster("Prob_Raster")

summary(r)

r

plot(r)

## Alternatively, you can generate a dummy raster. For example, a 10,000 x 100 matrix of random, uniform numbers between 0 and 1000.
r <- raster(matrix(runif(1000000, 0, 1000), ncol=100))   

## Change any NA values to zero. (This does not alter the original raster.)
pr <- values(r)       # Extract the values from all cells of r, and assign this vector of values to pr.

pr[is.na(pr)] <- 0    # Change all NAs to zeroes.

                                                       
 


