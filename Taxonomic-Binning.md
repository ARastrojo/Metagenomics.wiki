## Workflow

![Workflow](https://github.com/ARastrojo/Metagenomics/blob/main/images/taxonomy_class_megan_workflow.png)

## Introduction to read taxonomy classification

Here, we are going to work with shotgun sequencing reads from an environmental or host associated sample. We can assemble reads into contigs/scaffolds as we have done in *Unit 3* but we can also try to classify shotgun reads directly.

**Therefore, our aim here is to perform an initial taxonomy classification of the reads to obtain an overview of the sample prior to continue with more complex analysis.**

Obviously, short reads contain less information than contigs/scaffold but is a good idea to take a look to the read taxonomy profile to assess the quality of the samples, discarding contaminations.

### Binning vs classification

Although, performing a taxonomy classification of the reads could be considered as a grouping method to some extend (by taxonomy), the main goal of this classification is not the separation of the reads into different groups.

Grouping or binning is usually apply over reads or contigs, based on nucleotide composition frequencies or coverages/co-abundances, to create cluster of reads/contigs belonging to different species, which can then be taxonomically classified. Other more complex programs such as [MetaBat](https://bitbucket.org/berkeleylab/metabat/wiki/Home) or [CONCOT](https://concoct.readthedocs.io/), among others, are specially designed to perform reads/contigs binning ([Evaluating metagenomic binning tools paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-020-03667-3)).

**MetaBAT**

![MetaBat_pipeline](https://github.com/ARastrojo/Metagenomics/blob/main/images/MetaBat_pipeline.png)

Image from [MetaBat paper](https://peerj.com/articles/1165/).

**CONCOCT**

![CONCOCT](https://github.com/ARastrojo/Metagenomics/blob/main/images/CONCOCT_example.png)

Image from [CONCOCT paper](https://www.nature.com/articles/nmeth.3103).

### Reads alignment tools and databases

Read alignment could be performed using a standard sequence alignment program, such as [_BLAST_](https://blast.ncbi.nlm.nih.gov/Blast.cgi) (the Gold Standard), against the apropiate database.

> We are managing metagenomic data, and therefore we do not know *a priori* the organisms we have in the sample, so we cannot used other short read alignment tools (BWA, Bowtie2, etc) as these tools required a reference genome to align against.

However, we should to take into account that, in general, the number of reads usually exceed the number of contigs. Therefore, the computation time would be higher and sometimes impossible to perform due to hardware limitations. In the other hand, as reads are shorter than contigs, the amount of information is also reduced in reads, which could produce a high amount of unclassified reads. 

Because of that, it has been developed several specific aligning tools for short reads (*Kraken2* or *Centrifuge*) with a limited successful. For instance, _Kraken2_, a _kmer_ based aligner, is relatively popular for the initial taxonomy classification of genomic data, getting an overview of the species present in the data, allowing for the detection of contaminants. _Centrifuge_ was develop as an alternative to _kraken_ (version 1) but using the same indexing/searching scheme as _Bowtie2_ (and others). Both programs are fast but databases are limited to microorganisms (Archaea, Bacteria and Viruses) and human, and building other databases are difficult (althought possible). 

However, _Blast_ is stil considered the best aligner to beat. It is not the quickest program, but it has the highest sensitivity and specificity, and for that it is used a reference in the benchmarking of new aligners. 


**Online tools:**

- [MG-Rast](https://www.mg-rast.org/)
- [EBI-metagenomcis](http://www.ebi.ac.uk/metagenomics)
- [IMG/M](http://img.jgi.doe.gov/) (Integrated Microbial Genomics and Microbiomes)
- [MetaVir](http://metavir-meb.univ-bpclermont.fr/) (Viral metagenomics)
- [iMicrobe](http://imicrobe.us) (Several online tools)

**Sequence alignment programs:**

- [Blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi) (Gold Standard)
- [MMSeqs2](https://github.com/soedinglab/MMseqs2) (Blast-like aligner)
- [DIAMOND](https://github.com/bbuchfink/diamond) (Blast-like aligned)
- [Centrifuge](https://ccb.jhu.edu/software/centrifuge/manual.shtml) (Bowtie2-like, last update in 2016)
- [Kraken2](https://github.com/DerrickWood/kraken2/wiki/Manual) (*kmer* based, also searches translated sequences)

**Databases:**

- [GenBank at NCBI](https://www.ncbi.nlm.nih.gov/genbank/)
- [European nucleotide archive (ENA) at EBI](https://www.ebi.ac.uk/ena/browser/)
- [DNA data bank of Japan (DDBJ)](https://www.ddbj.nig.ac.jp/index-e.html)
- [Uniprot](https://www.uniprot.org/) (focused mainly in protein sequences)
- [Uniclust](https://uniclust.mmseqs.com/) (a clustered version of Uniprot at different level of identity)

> Genbank, ENA and DDBJ are synchronized, so the same sequence information can be obtained from al three databases. 