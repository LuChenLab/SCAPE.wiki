## 1. Download the data 

First you want to clone SCAPE repository to your local computer, either by direct download or using the following command.

**For the impatient,**

```shell
git clone https://github.com/LuChenLab/SCAPE

conda install mamba

conda create -n scape python=3.7.3

conda source activate scape

# if you don't install R, please run this
# mamba install -c conda-forge r-base

mamba install -c bioconda bedtools==2.26.0

pip install -r SCAPE/requirements.txt

python SCAPE/main.py apamix \
--bed SCAPE/example_data/GRCm38_utr.bed \
--bam SCAPE/example_data/chr1.bam \
--cb SCAPE/example_data/barcode.tsv \
-o ./tutorial \
--tag CB,UR \
--cores 12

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

zcat Mus_musculus.GRCm38.88.gtf.gz | bedtools sort -i /dev/stdin  | bgzip > Mus_musculus.GRCm38.88.sorted.gtf.gz

python SCAPE/main.py prepare \
--gtf Mus_musculus.GRCm38.88.sorted.gtf.gz \
--prefix GRCm38

```

The meaning of the required options are given as follows
- --gtf: the sorted gtf file, gzip or not both OK.
- --prefix: the prefix of output file name.

Check the output file. And notice that there is no 'Chr' prefix for chromosome id in this tutorial, user should make sure that the gtf file should match with file used for alignment.

```shell

$ head -n 3 GRCm38_utr.bed
1	30976	31109	+
1	34554	35481	-
1	69037	71585	+

```

We have also provide the bed file `example_data/GRCm38_utr.bed` that list the 3'UTR of the chosen genes. 

### part 2: APA inference

The following commands will estimate APA events in simulation datasets. The input files are three files
- GRCm38_utr.bed: the 3'UTR regions of genes
- chr1.bam: bam file containing mapped reads
- barcode.tsv: cell barcodes in scRNA-seq protocols, each line represents a cell.

Note that here we only simulate data for one cell, so `barcode.tsv` only contains one cell barcode, there should be more lines if you are running for real data scRNA-seq datasets.

```shell
$ cat example_data/barcode.tsv
AAAAAAAAAAAA
```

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
* --cb: a text file contains cell barcode information, each line represent for an individual cell.
* --tag: the name of tags in bam file indicate cell barcode and unique molecular identifier (UMI).
* --cores: how many cores will be used
* -o: output directory


Other customized options:

- --n_max_apa: The maximum number of pA sites. Default value is 5. You can set this number as large as possible, but this will take much longer running times. It is only recommended to increase this number if the discovered number of pA sites is 5. 
- --n_min_apa: The minimum number of pA sites. Default value is 1.
- --la_dis_arr : The distinct lengths of polyA lengths in the dataset.  if you want to customize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/polyA-size).
- --pmf_la_dis_arr TEXT  The the number of reads for each distinct polyA length. if you want to customize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/polyA-size).
-   --mu_f : The mean of insert size for illumina library. Default: 300. if you want to customize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/Obtaining-insert-size-distribution).
-   --sigma_f: The std of insert size for illumina library. Default: 50. if you want to customize this, please check [this](https://github.com/LuChenLab/SCAPE/wiki/Obtaining-insert-size-distribution).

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

