Welcome to the discrete-wavelet-transform-with-R wiki!
`
install.packages("rdwd")
library("wavethresh")
library(rdwd)
link <- selectDWD("Potsdam", res="daily", var="kl", per="recent")
file <- dataDWD(link, read=FALSE, dir="DWDdata", quiet=TRUE, force=NA)
clim <- readDWD(file, varnames=TRUE)`