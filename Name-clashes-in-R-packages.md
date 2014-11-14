Namespaces aim to eliminate name clashes when using R packages. Starting with R
3.0, [namespaces are *mandatory* for
packages](http://cran.r-project.org/doc/manuals/R-exts.html#Package-namespaces).

Yet name clashes can still happen. I’m uncertain how or why, but here’s a
reproducible name clash under R 3.0.2 using R packages
([<kbd>Gist</kbd>](https://gist.github.com/klmr/10019620)):

```splus
# R 3.0.2
library(DESeq) # 1.14.0
x = do.call(rbind, rep(list(read.table(text='1 2\n3 4')), 10))
m = c('V1', 'V2')
cds = estimateSizeFactors(newCountDataSet(x, m))
cds1 = estimateDispersions(cds, method='blind', fitType='local')
lp = function () 42
cds2 = estimateDispersions(cds, method='blind', fitType='local')
# Error in lp(c(…, :
#   unused argument (c(…))
```
