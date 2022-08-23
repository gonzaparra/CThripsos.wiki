Single cells can be very noisy and hence CT estimations may not be accurate.

We make use of the concept of metacells in order to decrease the effect of noise. Metacells are the result of aggregating cells based on clustering methods. Once clusters are assigned we can aggregate the cnv profiles of cells belonging to the same cluster by generating majority vote profiles. In short, majority vote profiles contain, for each genomic bin, the most popular CN state across all cells in the cluster. 

The first part of the code is the same as for single cells:

`library(CThripsos)`

We read the data

`Segments_Matrix <- read.table("matrix.txt", sep = "\t", stringsAsFactors = F, header = T, row.names = 1)`

We create metadata objects and store the CNV matrix in a CThripsos object

`CThripsosObject<-CreateCThripsosObject(Segments_Matrix)`

`window_length <-50000000`

`min_cnv_changes<-10`

`min_consec_cnvs <- 1`

We read the cluster assignments or generate a table with the following information where we contain to which cluster each cell is assigned:

`head(CellsClusters)`

cell_id cluster

1  Pellman_RPE.1_53       1

2 Pellman_RPE.1_435       1

3 Pellman_RPE.1_603       2

4 Pellman_RPE.1_555       2

5 Pellman_RPE.1_223       3

6 Pellman_RPE.1_365       3

We call the function that will create the metacells according to the cluster assignments and will store them inside of the CThripsos object:

`CThripsosObject<-CreateMetacells(CThripsosObject, CellsClusters)`

Finally, we can calculate CT on the metacells:

`CThripsosObject<-Calculate_CT_Metacells(CThripsosObject, window_length, min_cnv_changes, min_consec_cnvs)`

We can visualise the CT scoring across the genome for each metacell by using the following function:
`plot_MetacellsCT(CThripsosObject)`