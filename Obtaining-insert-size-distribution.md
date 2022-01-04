## 1. Prepare the single-exon genes.

You can prepare a file contained the chromosome, start, end, strand of single-exon genes, or using pre-prepared single-exon bed file in `example_data`. 

```R
library(rtracklayer)
# gtf with gzipped or not is both OK

gtf_file <- 'GRCm38.p5.genes.gtf.gz'
txdb <-
  GenomicFeatures::makeTxDbFromGFF(gtf_file)

exonsByTx <-
  GenomicFeatures::exonsBy(txdb, by = "tx", use.names = TRUE)

txByGe <-
  GenomicFeatures::transcriptsBy(txdb, by = "gene")

single_iso_gene <- txByGe[S4Vectors::elementNROWS(txByGe) == 1]

single_exon_iso <- exonsByTx[S4Vectors::elementNROWS(exonsByTx) == 1]

single_exon_iso <-
single_exon_iso[names(single_exon_iso) %in% unlist(single_iso_gene)$tx_name]


single_exon_iso <- unlist(single_exon_iso)

data.table::fwrite(
  data.frame(single_exon_iso)[, c(1:3, 5)],
  file = 'sinle_exon.bed',
  sep = '\t',
  row.names = F
)


```



## 2. Prepare paire map bam file

Followed snakemake pipeline in this [repo](https://github.com/zhou-ran/workflows/tree/master/DropSeq_processing) with your own dataset, or using the prepared bam in `example_data/example.bam`



```
snakemake -s Snakefile.smk
```



## 3. Estimate insert size

here is the document

```shell
$ python script/calc_insert_size.py

NAME
    calc_insert_size.py

SYNOPSIS
    calc_insert_size.py BAMFILE SINGLEEXONBED OUTPREFIX

POSITIONAL ARGUMENTS
    BAMFILE
    SINGLEEXONBED
    OUTPREFIX

NOTES
    You can also use flags syntax for POSITIONAL ARGUMENTS
    
    
$ python script/calc_insert_size.py example_data/example.bam example_data/single_exon.bed toy
```



you will get a text file which was contained insert size for each pari end read, and a pdf named toy.pdf.



```shell
$ cat toy.txt
365
361
361
298
390
435
408
364
404
276
275
404
346
391
321
377
377
365
...
```



![insert_size](https://github.com/LuChenLab/SCAPE/blob/main/image/insert_size.png)

