## 1. Download the data 

First you want to clone SCAPE repository to your local computer.

```shell
$ git clone https://github.com/LuChenLab/SCAPE

```

Then you will find the toy example files in folder `example_data` to start the analysis, which contains the following files
* chr1.bam: simulated single-end scRNA-seq datasets
* GRCm38_utr.bed: gtf file contains the gene annotations
* barcode.tsv: text file contains the cell barcode information

This is a simulated single-end dataset using mouse annotations, which contains 500000 reads for 10 genes. 


## 2. Run SCAPE

The analysis consists of two parts. 

- The first part is preprocessing the reads so that only reads fall into the 3'UTR are extracted.
-  The second part is to estimate APA events from the given bam file.

### part 1: preprocessing
Download GTF files from [Ensembl database](https://www.ensembl.org/info/data/ftp/index.html)
Since we are using the mouse genome, we choose the [mouse genome](http://ftp.ensembl.org/pub/release-105/gtf/mus_musculus/) annotations. You can download "Mus_musculus.GRCm38.88.gtf.gz" for this analysis.

```shell

zcat Mus_musculus.GRCm38.88.gtf.gz | bedtools sort -i /dev/stdin  | bgzip > Mus_musculus.GRCm38.88.gtf.gz

python SCAPE/main.py prepare \
--gtf Mus_musculus.GRCm38.88.gtf.gz \
--prefix GRCm38

```

The meaning of the required options are given as follows
- --gtf: the sorted gtf file, gzip or not both OK.
- --prefix: the prefix of output file name.

Check the output file.

```shell

$ head -n 3 GRCm38_utr.bed
1	30976	31109	+
1	34554	35481	-
1	69037	71585	+

```

If you didn't prepare a bed file, we prepared a toy bed file for this tutorial in `example_data/GRCm38_utr.bed`.

### part 2: APA inference


Note that the `barcode.tsv` contains the valid cell barcode for calling APA events, and each line represent a cell.

```shell
$ cat example_data/barcode.tsv
AAAAAAAAAAAA
```


The following commands will estimate APA events in simulation datasets.

```shell

python SCAPE/main.py apamix \
--bed example_data/GRCm38_utr.bed \
--bam example_data/chr1.bam \
--cb example_data/barcode.tsv \
-o ./tutorial \
--tag CB,UR \
--cores 4

```



The meaning of the required options are given as follows
* --bed: a text file contains  3'UTR's genome coordinate which was splitted by tab.
* --bam: a bam file contains sequence alignment information.
* --cb: a text file contains cell barcode information, each line represent for a individual cell.
* --tag: the name of tags in bam file indicate cell barcode and unique molecular identifier (UMI).
* --cores: how many cores will be used
* -o: output directory



Other personalized options:

- --n_max_apa: The maximum number of pA sites. Default value is 5.
- --n_min_apa: The minimum number of pA sites. Default value is 1.
- --la_dis_arr : The distinct lengths of polyA lengths in the dataset.  if you want to personalize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/polyA-size).
- --pmf_la_dis_arr TEXT  The the number of reads for each distinct polyA length. if you want to personalize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/polyA-size).
-   --mu_f : The mean of insert size for illumina library. Default: 300. if you want to personalize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/Obtaining-insert-size-distribution).
-   --sigma_f: The std of insert size for illumina library. Default: 50. if you want to personalize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/Obtaining-insert-size-distribution).


### check outputs
`tutorial/pasite.csv.gz` is the final output, the first and second columns was pA sites ( `chromosome:mean_of_pA_site:beta_of_pA_site:strand`) and its abundance after deduplicates. 

```shell
$ zcat pasite.csv.gz | head -n 10
,AAAAAAAAAAAA
1:6275401:72:+,168
1:6275770:9:+,4856
1:6276031:45:+,2498
1:6276328:18:+,1384
1:7172597:54:+,208
1:7173101:72:+,6006
1:7173542:9:+,3783
1:9576407:9:+,112
1:9576758:36:+,1430
```

