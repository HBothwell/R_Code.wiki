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


