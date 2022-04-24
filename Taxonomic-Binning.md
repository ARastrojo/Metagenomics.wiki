## Workflow

![Workflow](https://github.com/ARastrojo/Metagenomics/blob/main/images/taxonomy_class_megan_workflow.png)

## Introduction to read taxonomy classification

Here, we have performed shotgun sequencing from a community we are interested in (environmental or host associated sample).  We can assamble reads into contigs/scaffolds as we have done in _Unit 3_ but we can also try to classify shotgun reads directy. 

**Therefore, our aim here is to perform an initial taxonomy classification of the reads to obtain an overview of the sample prior to continue with more complex analysis. **

Obvisouly, short reads contain less information than contigs/scaffold but is a good idea to take a look to the read taxonomy profile to assess the quality of the samples, discarding contaminations. 

### Binning vs classification  

Although, performing a taxonomy classification of the reads could be considered as a gruping method (by taxonomy), the main goal of this classification is not the separation of the reads in groups.  

Grouping or binning is usually apply on reads or contigs, based on nucleotide composition frequencies or coverages/co-abundances, to create cluster of reads/contigs belonging to different species, which can then be taxonomy classified. Other more complex programs such as [MetaBat](https://bitbucket.org/berkeleylab/metabat/wiki/Home) or [CONCOT](https://concoct.readthedocs.io/), among others, are specially designed to perfom reads/contigs binning ([Evaluating metagenomic binning tools paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-020-03667-3)).

![MetaBat_pipeline](https://github.com/ARastrojo/Metagenomics/blob/main/images/MetaBat_pipeline.png)
Image from [MetaBat paper](https://peerj.com/articles/1165/).

![CONCOCT](https://github.com/ARastrojo/Metagenomics/blob/main/images/CONCOCT_example.png)
Image from [CONCOCT paper](https://www.nature.com/articles/nmeth.3103).
