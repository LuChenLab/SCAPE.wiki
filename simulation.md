# 1. Simulate the 3'-tagged RNA-seq datasets



Following the snakemake [workflow](https://github.com/LuChenLab/SCAPE/tree/main/simulation), then generate a bam file `align/simu_seAligned.sortedByCoord.out.addtag.bam`. 

```shell
$ git clone https://github.com/LuChenLab/SCAPE

$ cd SCAPE/simulation

# install requirement for each tools and run

$ snakemake -s simu_run.py

```



We also prepared a toy bam file in `example_data/chr1.bam` for quikly following the tutorial.



## 2. Run SCAPE



Estimate APA events in simulation datasets, 



```shell
python SCAPE/main.py apamix \
--bed example_data/chr1_utr.bed \
--bam example_data/chr1.bam \
--cb example_data/exabarcode.tsv \
-o ./tutorial \
--tag CB,UR \
--cores 12
```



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

