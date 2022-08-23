# Cthripsos can calculate chromothripsis (CT) based on scDNA-seq CNV data.

The input consists in a matrix containing the CNV profiles for the single cells in the dataset. The matrix is formatted such as the rows correspond to the genomic bins and columns correspond to cells. 

`library(CThripsos)`

`Segments_Matrix <- read.table("matrix.txt", sep = "\t", stringsAsFactors = F, header = T, row.names = 1)`

`dim(Segments_Matrix)`

We generate the CThripsos object which will store the cnv information for each cell as well as the metadata that consists in the genomic bins information as well as the cell ids. 

`CThripsosObject<-CreateCThripsosObject(Segments_Matrix)`

We have to define 3 variables that will be used to score CT across the CNV profiles of single cells.

`window_length <-50000000`

`min_cnv_changes=10`

`min_consec_cnvs <- 1`

`CThripsosObject<-Calculate_CT_Cells(CThripsosObject, window_length, min_cnv_changes, min_consec_cnvs)`

# Results

CThripsos generates different outputs based on the CNV profiles of single cells that can be found inside of the following data structure: 

`CThripsosObject$CTData`