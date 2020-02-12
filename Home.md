## How to use ComplexHeatmap to prepare fancy heatmap image
```r
library("RColorBrewer")
library("gplots")
library("pheatmap")
library("d3heatmap")
library("dendextend")
library("ComplexHeatmap")
library("circlize")
```

### Example 1
```r
set.seed(123)
mat = matrix(rnorm(2000), nrow=200,ncol=10)
head(mat)
rownames(mat) = paste0("R", 1:200)
colnames(mat) = paste0("C", 1:10)
column_ha = HeatmapAnnotation(foo1 = runif(10), bar1 = anno_barplot(runif(10)))
row_ha = rowAnnotation(foo2 = runif(200), bar2 = anno_barplot(runif(200)))
Heatmap(mat, name = "mat", top_annotation = column_ha, right_annotation = row_ha)
```