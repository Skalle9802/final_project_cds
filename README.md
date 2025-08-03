# spatial_project

## Plotting ship traffic in Danish waters

Spatial Project for my exam, 2025 by Christian Johannes Noergaard
Pedersen

### Description:

The intent of this project is to create a shiny/leaflet app, for which
to view and interact with a subset of (usually 50, as it says in the
code) a user-defined amount of unique-MMSI ships around danish waters.

### Reproducibility

The following packages were installed

data.table 1.16.4

dplyr 1.1.4

geosphere 1.5-20

ggplot2 3.5.1

leaflet 2.2.2

lubridate 1.9.4

purrr 1.0.4

shiny 1.10.0

Also, since the slice of ships is *supposed* to be random, I also
designate a seed in the slice generation, so that the exact results I
got can be obtained, if one so wished. If one wishes for it to be truly
random, comment out the set.seed() in line 238.

### Data:

The data for this project are the AIS files, published by the Danish
Marine Authority. Historical data, up to a few days prior to the actual
date, are publically available. I chose the latest full 7 weekdays
available at the time of downloading, the 19th of may through the 25th,
2025. The files available are .csv files. Because of hardware
constraints I had to some preprocessing to be able to run the scripts,
such as converting the .csv files into a series of .rds files, thus
decreasing size and increasing readability for my machine.

### running the project:

The project is split up into 2 .Rmd scripts. To run it successfully, you
simply have to run through the preprocessing scripts, if you don't
already have the series of folders with .rds files, and afterwards run
the analysis script. This will print out some quantitative graphs over
boating in the specified time-frame, and lastly it will create a
shiny/leaflet app, showing the chosen amount of ships subset during one
whole day of sailing.
