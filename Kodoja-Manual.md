# Kodoja Manual: 1.0 (Describes Kodoja version 0.0.6)

## Description
Kodoja is a bioinformatics workflow that takes RNA-seq data files and uses k-mer profiling to identify virus sequences that are present. It combines two existing tools, Kraken (1) for taxonomic classification using k-mers at the nucleotide level and Kaiju (2) for sequence matching at the protein level. 

Kodoja has three main components
(a) kodoja_build: for database generation for Kraken and Kaiju 
(b) kodoja_search: for taxonomic classification of RNA-seq reads
(c) kodoja_retrieve: for extraction of viral sequences by species for downstream analysis.   

Kodoja can be used in two ways: 
* at the command line in Linux
* as a tool in Galaxy

## 1.0 Using Kodoja at the command line in Linux
### 1.1 Download  kodoja scripts using Bioconda
Bioconda: https://anaconda.org/bioconda/kodoja. Install the code and all its dependences using     

``conda install -c bioconda kodoja``

Kodoja has multiple tools it depends on, and if you already have some of the tools installed you might find that the version required by Kodoja is different to the version you already have installed (for example Kodoja requires Jellyfish 1.1.12 and you might have version 2.2.6 installed). If this is the case Kodoja will fail with a warning message to inform you if a tool version installed is different. To bypass this you need to create a separate conda environment, before you install kodoja

``` bash
conda create –n kodoja
source activate kodoja
conda install –c bioconda kodoja
```

