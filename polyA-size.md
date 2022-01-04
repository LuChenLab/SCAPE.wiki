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
plot(density(dt_length[dt_length > 10]))
```



![polyA_tail](https://github.com/LuChenLab/SCAPE/blob/main/image/polyA_tail.png)