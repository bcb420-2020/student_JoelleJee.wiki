== Objective ==
* Choose an interesting data set that satisfies the below criteria:
** human cells or tissue
** interesting experiment that reflects a physiological response to an experimental condition
** complete coverage of expression data
** high-quality experiment
* Clean data and map to HUGO symbols
* Normalize data
* Properly document the result and the interpretation of it

== Procedure ==
Data:
* Selected [https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE40266 GSE40266] as it satisfies all criteria stated in the objective

All procedures below are done on R Notebook.

Data Installation:
# Install and load package GEOquery Bioconductor package

