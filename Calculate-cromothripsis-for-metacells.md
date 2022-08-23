Single cells can be very noisy and hence CT estimations may not be accurate.

We make use of the concept of metacells in order to decrease the effect of noise. Metacells are the result of aggregating cells based on clustering methods. Once clusters are assigned we can aggregate the cnv profiles of cells belonging to the same cluster by generating majority vote profiles. In short, majority vote profiles contain, for each genomic bin, the most popular CN state across all cells in the cluster. 



`head(CellsClusters)`

`cell_id cluster`
`1  Pellman_RPE.1_53       1`
`2 Pellman_RPE.1_435       1`
`3 Pellman_RPE.1_603       1`
`4 Pellman_RPE.1_555       1`
`5 Pellman_RPE.1_223       1`
`6 Pellman_RPE.1_365       1`

CThripsosObject<-CreateMetacells(CThripsosObject, CellsClusters)

CThripsosObject<-Calculate_CT_Metacells(CThripsosObject, window_length, min_cnv_changes, min_consec_cnvs)

plot_MetacellsCT(CThripsosObject)