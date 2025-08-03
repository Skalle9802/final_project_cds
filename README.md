# spatial_project 2025: 

## How Did the Nordstream 2 Sabotage Affect Marine Traffic in the Baltic Sea around Bornholm? 

Spatial Project for my exam, 2025 by Christian Johannes Noergaard
Pedersen

### Description:

The intent of this project was to create plots with the intent of
studying the movement patterns and numbers of a selection of
ship types in the Baltic sea, surrounding Bornholm

### Reproducibility

The following packages were installed

data.table 1.16.4

dplyr 1.1.4

ggplot2 3.5.1

lubridate 1.9.4

rnaturalearth 1.0.1

sf 1.0 – 1.9

Also, since the slice of ships is *supposed* to be random, I also
designate a seed in the slice generation, so that the exact results I
got can be obtained, if one so wished. If one wishes for it to be truly
random, comment out the set.seed() in line 238.

### Data:

The data for this project are the AIS files, published by the Danish
Marine Authority. Historical data, up to a few days prior to the actual
date, are publically available. I chose 2 dataset folders: 09/2022
and 10/2022, however I manually picked through the folders to end up
with date ranges from 10/09 - 20/09 and 1/10 - 10/10 
The files available are .csv files. Because of hardware
constraints I had to some preprocessing to be able to run the scripts,
such as converting the .csv files into a series of .rds files, thus
decreasing size and increasing readability for my machine.

### running the project:

The project is split up into 2 .Rmd scripts. To run it successfully, you
simply have to run through the preprocessing scripts, if you don't
already have the series of folders with .rds files, and afterwards run
the analysis script. This will print out some quantitative graphs over
boating in the specified time-frame, as well as linestring- and
heatmap plots.
