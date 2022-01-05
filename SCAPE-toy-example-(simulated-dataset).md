## 1. Download the data 

First you want to clone SCAPE repository to your local computer.

```shell
$ git clone https://github.com/LuChenLab/SCAPE

```

Then you will find the toy example files in folder `example_data` to start the analysis, which contains the following files
* chr1.bam: simulated pair-end scRNA-seq datasets
* chr1_utr.bed: gtf file contains the gene annotations
* exabarcode.tsv: XXXX

This is a simulated single-end? or pair-end? scRNA-seq using mouse? or mouse annotations?, which contains reads for XXX and XXX genes. 


## 2. Run SCAPE

The analysis consists of two parts. The first part is preprocessing the reads so that only reads fall into the 3'UTR are extracted. The second part is to estimate APA events from 

### part 1: preprocessing
Download GTF files from [Ensembl database](https://www.ensembl.org/info/data/ftp/index.html)
Since we are using the mouse genome, we choose the [mouse genome](http://ftp.ensembl.org/pub/release-105/gtf/mus_musculus/) annotations. You can download "Mus_musculus.GRCm39.105.gtf.gz" for this analysis.

### part 2: APA inference

The following commands will estimate APA events in simulation datasets.

```shell
python SCAPE/main.py apamix \
--bed example_data/chr1_utr.bed \
--bam example_data/chr1.bam \
--cb example_data/exabarcode.tsv \
-o ./tutorial \
--tag CB,UR \
--cores 2
```

```shell
inclusion of these parameters?

--n_max_apa INTEGER    The maximum number of pA sites. Default value is 5.
                         [required]
  --n_min_apa INTEGER    The minimum number of pA sites. Default value is 1.
                         [required]
  --max_utr_len INTEGER  The maximum length of UTR. Default value is 6000.
  --la_dis_arr TEXT      The distinct lengths of polyA lengths in the dataset.
                         Default: np.arange(self.min_LA, self.max_LA, 10).
                         User counld pass `[10, 30, 50, 70, 90, 110, 130]`
  --pmf_la_dis_arr TEXT  The the number of reads for each distinct polyA
                         length. .Default: Unif(min_LA, max_LA). [309912,
                         4107929, 802856, 518229, 188316, 263208, 101]
  -v, --verbose          Verbose mode
  --help                 Show this message and exit.
```

The meaning of options are given as follows
* --bed
* --bam
* --cb
* --tag
--cores
* -o: output directory


### part 3: check outputs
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

