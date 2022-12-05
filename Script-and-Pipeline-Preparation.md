# Script and Pipeline Preparation

- Open the `runMetaPipe.sh` script and enter the paths to the different files and directories indicated.
## Required Variables:
- **NanoMetaPipe**: Enter the full path to where the main NanoMetaPipe python script. e.g. `path/to/NanoMetaPipe.py`
- **reference**: Enter the full path to host or contaminant reference genome e.g. `path/to/host_reference.fasta`
- **basecalled**: Enter the full path to the folder holding basecalled reads e.g. `path/to/basecalled/pass`
- **barcodes**: Give the barcodes that were used to label the isolates in quotations, separated by space e.g `"barcode05" "barcode06"`
- **isolates**: What are the isolate names/IDs for the isolates used. Please enter the isolates in order of the barcodes used in quotations, separated by space; i.e., barcode05 is MFMRCFS1622_DNA. *Isolates must include either DNA or dscDNA to indicate the sequence type* e.g. `"MFMRCFS1622_DNA" "MFMRCFS1622_dscDNA"`
- **kraken**: Full path to installed kraken package e.g. `path/to/kraken2_package/scripts/kraken2`
	- if kraken is installed via conda, enter: `kraken2`
- **kraken_DB**: Full path to installed Kraken database e.g. `path/to/kraken_db`
- **sequence_type**: Provide the type of sequence data being used. Can be `dna`, `cdna` or `both`
- **bracken**: Full path to installed kraken package e.g. `path/to/bracken_package/bracken`
	- if bracken is installed via conda, enter: `bracken`
- **ncbi_db**: Full path to the local NCBI *nt* database e.g. `/path/to/databases/ncbi`
## Optional Variables:
Several optional variables are available in the full options of the `NanoMetaPipe.py` script. See [[NanoMetaPipe Options]] for these. 
Some of these additional variables have been added to the `runMetaPipe.sh` script. You can add additional variables as you see fit and adding these variables to the `run` command of the `runMetaPipe.sh` script.
- **threads**: Number of threads to use e.g `32`
- **gff**: Enter the full path to host or contaminant GFF associated with the reference genome e.g. `path/to/host_reference.gff`
- **output**: Enter the full path to the output folder. Folders will be made within this provided path e.g. `path/to/output/folder`
- **demultiplexer**: Choose the demultiplexing algorithm to use to demultiplex your basecalled reads. Can be `qcat` or `guppy`
- **cdna_reads**: Enter the path to the cDNA read FASTQ files. e.g `"path/to/cDNA_reads_F.fastq" "path/to/cDNA_reads_R.fastq"`
- **cdna_adapters**: Enter the path to the adapters used for the sequencing library for the cDNA sequences e.g. `path/to/adapters` e.g. TruSeq3.fa
- **krakenDB**: Enter the path to the kraken database `path/to/KrakenDB`
- **maxMem**: Provide the maximum memory to use throughout the pipeline. *Note: the max memory must be large enough to hold your entire kraken database in memory plus extra memory for overhead. e.g. the full size of the kraken database in the instructions is ~138GB. Hence, the max memory to use for such a size would be 150GB*
- **krakThres**: Enter the threshold to be used for kraken classification e.g. `2`
- **dnaFilt**: Enter the filter length threshold for the DNA sequence reads e.g. `500`
- **cDNAFilt**: Enter the filter length threshold for the cDNA sequence reads e.g `100`
- **brackenThres**: Enter the minimum number of kmers that must be matched to allow for bracken re-estimation e.g. `20`
- **kraken_mode**: Choose where to carry out taxonomic classification of reads, assemblies or both. Can be `reads`, `assembly` or `both`