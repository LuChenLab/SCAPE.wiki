## 1. Prepare pair mapped bam file



Followed snakemake pipeline in this [repo](https://github.com/zhou-ran/workflows/tree/master/DropSeq_processing) with your own dataset, or using the prepared bam in `example_data/example.bam`



```
snakemake -s Snakefile.smk
```



## 2. Estimate polyA tail part



Using R (4.0.1) to extract the length of polyA on cDNA.

```R
sub_bams <- GenomicAlignments::readGAlignments(
  'example.bam',
  use.names = T,
  param = Rsamtools::ScanBamParam(
    which = GenomicRanges::GRanges(),
    tag = c("DT"),
    flag = Rsamtools::scanBamFlag(
      isPaired = TRUE,
      isFirstMateRead=TRUE,
      isSupplementaryAlignment = FALSE,
      isSecondaryAlignment = FALSE
    )
  )
)

dt_length <- nchar(mcols(sub_bams)$DT)
plot(density(dt_length[dt_length >= 10]))
```

![polyA_tail](https://github.com/LuChenLab/SCAPE/blob/main/image/polyA_tail.png)

Prepare the `la_dis_arr` and `pmf_la_dis_arr` for apamix

```R

empDis <- fitur::fit_empirical(dt_length[dt_length >= 10])

la_dis_arr <- c(10, 30, 50, 70, 90, 110, 130)
pmf_la_dis_arr <- rep(0, length(la_dis_arr))
names(pmf_la_dis_arr) <- c(10, 30, 50, 70, 90, 110, 130)

tmp_val <- unlist(empDis$dempDis(1:130)[c(10, 30, 50, 70, 90, 110, 130)])
pmf_la_dis_arr[names(tmp_val)] <- unname(tmp_val)

print(la_dis_arr)
# [1]  10  30  50  70  90 110 130

print(pmf_la_dis_arr)
#           10           30           50           70           90          110          130 
# 1.822616e-04 1.353206e-01 1.952803e-04 8.679124e-06 0.000000e+00 0.000000e+00 0.000000e+00 

```


Then call APA with estimated `pmf_la_dis_arr`

```shell
python SCAPE/main.py apamix \
... \
--la_dis_arr '[10, 30, 50, 70, 90, 110, 130]' \
--pmf_la_dis_arr '[1.822616e-04,1.353206e-01,1.952803e-04m,8.679124e-06m,0.000000e+00m,0.000000e+00m,0.000000e+00 ]'

```


