## Taxonomy classification using DIAMONG+MEGAN

## 1. Pre-processing

### 1.1. Create a folder in /home/bgm/Documents/:

```bash
mkdir -p /home/${USER}/Documents/unit_4
cd /home/${USER}/Documents/unit_4
```
Download file Virome1.zip (from Moodle/Unit_4) and unzip it into Unit_4 folder.

### 1.2. Perform quality filtering and decontamination as in Unit_3

```



```


## 2.  Blastx comparison of decontaminated high-quality reads with a viral protein database: Diamond is an ultrafast alternative to BLAST and is already installed in the VB.

2.1. Download RefSeq viral proteins available at NCBI and prepare the database for Diamond.

2.1.1. We are going to use a Refseq database of viral proteins. You can
get this database from NCBI ([ftp://ftp.ncbi.nlm.nih.gov/refseq/release/viral/](ftp://ftp.ncbi.nlm.nih.gov/refseq/release/viral/)). You
have to download it in three separated files (viral.1.protein.faa.gz, viral.2.protein.faa.gz and viral.3.protein.faa.gz)

2.1.2. Move the files to Documentos/unit_4, extract the fasta files with “gunzip” and joined them into a single multifasta file with the command “cat”.

~/Descargas$ mv viral.*.protein.faa.gz ../Documentos/unit_4
~/Documentos/unit_4$ gunzip viral.1.protein.faa.gz
~/Documentos/unit_4$ gunzip viral.2.protein.faa.gz
~/Documentos/unit_4$ gunzip viral.3.protein.faa.gz
~/Documentos/unit_4$ cat viral.*.protein.faa.gz > viral.protein.faa
~/Documentos/unit_4$ grep -c “>” *faa

2.1.3. Set up the reference database for Diamond
~/Documentos/unit_4$ diamond makedb --in viral.protein.faa -d viralproteins

This will create a binary DIAMOND database file with the name: viralproteins.dmnd

Sometimes this library is required:
sudo apt install libnss-db

2.2. Then proceed with the alignment task using the blastx command:

~/Documentos/unit\_4$ diamond blastx -d viralprotein.dmnd -q I-HQuality.fastq -o I\_Vs_viralprotein.m8

Reported 21723 pairwise alignments, 22052 HSPs.
5141 queries aligned.
2.3. The output is in blast tabular format and we can have a look to these outputs:

~/Documentos/unit\_4$ head -n 20 Bact1HQ\_Vs_viralprotein.m8

This is the meaning of the 12 columns:
1.-qseqid means Query Seq-id
2.-sseqid means Subject Seq-id
3.-pident means Percentage of identical matches
4.-length means Alignment length
5.-mismatch means Number of mismatches
6.-gapopen means Number of gap openings
7.-qstart means Start of alignment in query
8.-qend means End of alignment in query
9.-sstart means Start of alignment in subject
10.-send means End of alignment in subject
11.-evalue means Expect value
12.-bitscore means Bit score

2.4. We can take the accession number of one of the hits (column 2) and paste in NCBI. Then you can repeat this step one by one several thousand times to have a taxonomic profile of these metagenomes. Alternatively, you can use a specific program which take the comparison output of Blast or Diamond and gives you back the result for all the matches together in a graph (see the next step of the tutorial).
 
3\. Parsing BLAST tabular outputs with MEGAN6

MEGAN6 analyses the taxonomic content of a set of DNA reads aligned with a NCBI
dataset and assigns reads into a taxonomy tree.

3.1. If you are working on your own laptop without VB, you can download MEGAN
by searching Megan6 taxonomy in google, click on Megan6-download (https://software-ab.informatik.uni-tuebingen.de/download/megan6/welcome.html), go to “old mapping files and installers” and download the Community Edition file (MEGAN\_Community\_unix\_6\_15_0.sh
for linux, MEGAN\_Community\_macos\_6\_15\_0.dmg for mac and MEGAN\_Community\_windows-x64\_6\_15\_0.exe for windows).

While installing, accept the agreement without reading (as you usually do) and set the dedicated memory to 10Gb.

Finally you must download a mapping file (prot_acc2tax-Jul2019X1.abin.zip) from Old mapping files. Unzip this mapping file into MEGAN/tools/ ( or into MEGAN/ folder directly for windows).

3.2. Open the program in the VB:
~/Documentos/unit_4$ MEGAN

3.3. Import one of the Diamond blast output files (ending in .m8.) to the MEGAN6
graphical user interface:

3.4. To specify the BLAST output file, click on the folder at the right and in the
new window. Then, click on the “Files of Type” tab to choose “All files” and select the
diamond blast tabular file ending in .m8 . Click on open.

3.5. Choose the BlastTab format and the Blastx mode.

3.6 Load also the original reads (in fastq format) used for the Blastx.

3.7. Click on Next and Load the Accession mapping file. In the VB, this file was downloaded and extracted in Documentos/unit\_3/ folder: prot\_acc2tax-Jul2019X1.abin

3.8. In the last tab “LCA Params”, reduce the “Top percent” parameter to 0.01 to
estimate taxonomy from alignments with e-values very similar to that of the best hit, and the Min Support to 1 to consider queries with a single hit in the viral protein database.

3.9. Click on “Apply”

3.10. Once you have the graphical overview of the taxomomic composition of viruses in
the saliva virome and microbiome explore MEGAN6 options:

1.  Change the taxonomic level in “Rank” to Genera, Species or Family.
2.  Expand or collapse the tree or change the tree format
3.  In the Tree tab, choose “Show Number of Summarized”
4.  We can copy data by clicking on Options/List Summary, paste de data in LibreOffice or Excel using “:” to divide data in columns.
5.  Check the alignments from a specific taxon by clicking on that with the right
    mouse button. Select “Inspect” option.
6.  We can change LCA parameters in Options and increase the minimal score to 60
    and low the max e-value allow to 10-10 and the min complexity to 0.5 in order to
    reduce false positive alignments.
7.  Compare the two blast taxonomy compositions together in File/Compare and
    use “Normalized Counts”.
     
    HOMEWORK

Follow the workflow of this tutorial for the taxonomic binning of the virome assembled as homework in the unit_3.

1.- Create an Excel or LibreOffice document with the taxonomic composition (at family
level) of the virome.

2.- Write a short report of two pages in English or in Spanish with the most
relevant results (two figures maximun) with the taxonomy assessment of the virome at family level. Discuss about the sample origin and compare the most abundant hits with the taxonomy of the most abundant contigs (Blastx in NCBI).

3.-Join this file with that of the unit\_3 homework and submit it in pdf format as a task in Moodle\_unit_4.

Deadline: 7th May.