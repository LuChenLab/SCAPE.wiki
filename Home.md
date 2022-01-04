Welcome to the SCAPE wiki

SCAPE (**S**ingle **C**ell **A**lternative **P**olyadenylation using **E**xpectation-maximization) is a tool to explore alternative polyadenylation at single cell level based 3'-tag sequencing data.

Some jargons 
* pA site: polyadenylation site. 
* APA: alternative polyadenylation. 
* polyA: a stretch of A residues. 

## General introduction
SCAPE models the scRNA-seq data as a mixture of K isoform components and one noise component, i.e. a read either comes from an APA isoform or belongs to noise. The i th (i = 1…K) isoform component has three parameters: (a) the mean position of the pA site α_i, (b) the standard deviation (std) of the pA site β_i, (c) the weight or proportion π_i. The number of components is automatically selected using Bayesian Information Criterion (BIC). We use the Expectation-Maximization (EM) algorithm and numerical optimization to infer the parameters.

## Examples
* [SCAPE toy example (simulated dataset) ](https://github.com/LuChenLab/SCAPE/tree/main/simulation)
* [Pair-end scRNAseq datasets (Microwell-seq)](Run-SCAPE-on-pair-end-scRNAseq-datasets-(Microwell-seq))
* [Single-end scRNAseq datasets (10X genomics)](Run-SCAPE-on-single-end-scRNAseq-datasets-(10X-genomics))
* [Differential APA analysis (Mouse brain vs bone marrow, R)](Differential-APA-analysis-(Mouse-brain-vs-bone-marrow,-R))
* [APA dynamics analysis (mouse HSC, R)](APA-dynamics-analysis-(mouse-HSC,-R))

## Other topics
* [Change default parameters of SCAPE](Change-default-parameters-of-SCAPE)
* [Estimate insert size distribution from scRNA-seq data (mouse scRNA-seq example) ](Obtaining-insert-size-distribution) 
* [Estimate polyA length distribution from scRNA-seq data (mouse scRNA-seq example) ](polyA-size) 

## Questions
Visit [issues](https://github.com/LuChenLab/SCAPE/issues) or contact [@zhou-ran](https://github.com/zhou-ran) regarding bioinformatics issues, [@chengl7](https://github.com/chengl7) regarding statistics/algorithm issues.




