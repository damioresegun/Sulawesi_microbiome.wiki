# Installation
## Individual downloads:
- ### Guppy
	- This pipeline was developed with Guppy version 6.0.1
	- However this should be compatible with any guppy version from version 5+
	- To get Guppy version 6.0.1 enter:
	`wget https://mirror.oxfordnanoportal.com/software/analysis/ont-guppy_6.1.1_linux64.tar.gz`
	- This will download the package into your current directory
## Conda downloads:
Firstly install `mamba` into your conda-base: 
```bash
# install mamba
conda install mamba -n base -c conda-forge
```
### Easy Install
To make it easy for you, I have included a yaml file for easy conda installation.
### NanoMetaPipe
To install the most up-to-date versions of the tools described in the [[NanoMetaPipe Overview]], do the following:
```bash
# create an environment for the main pipeline: NanoMetaPipe
conda create -n metagenomics_env
# activate the environment
conda activate metagenomics_env
# install the packages
mamba install -c conda-forge -c bioconda assembly-stats bcftools bedtools biom-format blast biopython blast bowtie2 bracken bwa bwa-mem2 fastool fastqc flye jellyfish kraken2 krakentools kraken-biom krona minimap2 nanofilt nanoplot nanoqc ont-fast5-api pigz pip porechop python qcat quast racon samtools sra-tools trimmomatic trinity
# After installation, run additional steps to update taxonomies
ktUpdateTaxonomy.sh
# For your information, when you want to exit out of an environment to activate another one use:
conda deactivate
```
### Classification confirmation
Again, the easiest way to install these tools is via conda:
```bash
# create environment
conda create -n hmm
# activate
conda activate hmm
# install packages
mamba install -c bioconda -c conda-forge hmmer vsearch muscle trimal pigz
```
### R
To install R, please go to the official website: https://www.r-project.org/ and install the R package that suits your system.
After this, we would also recommend you install RStudio to carry out Microbiome analysis: https://posit.co/download/rstudio-desktop/
## Databases
### Kraken Databases
Below is a guide to download and install the full RefSeq nucleotide database for Kraken taxonomic classification
```bash
# make the folder
mkdir Kraken_DB
# download the taxonomy files
kraken-build --download-taxonomy --db Kraken_DB --threads 12
# download the libraries you want for your database
# bacteria
kraken2-build --download-library bacteria --db Kraken_DB --threads 12 --no-masking
# viruses
kraken2-build --download-library viral --db Kraken_DB --threads 12 --no-masking 
# protozoa
kraken2-build --download-library protozoa --db Kraken_DB --threads 12 --no-masking 
# fungi
kraken2-build --download-library fungi --db Kraken_DB --threads 12 --no-masking 
# archaea
kraken2-build --download-library archaea --db Kraken_DB --threads 12 --no-masking 
# plant
kraken2-build --download-library plant --db Kraken_DB --threads 12 --no-masking 
# plasmids
kraken2-build --download-library plasmids --db Kraken_DB --threads 12 --no-masking
```
- In some instances, an error might occur during the installation of the database after running the `kraken2-build` command:
	```bash
		ERROR: "rsync_from_ncbi.pl: unexpected FTP path (new server?) for https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/900/128/725/GCF_900128725.1_BCifornacula_v1.0"
	```
	- This can be solved by opening the `rsync_from_ncbi.pl` script that is installed along with kraken2 and change line below:
	```perl
		# original line
		if (! ($full_path =~ s#^ftp://${qm_server}${qm_server_path}/##)) { 
		# changed to:
		if (! ($full_path =~ s#^https://${qm_server}${qm_server_path}/##)) {
	```
- Other errors that can come up during installation is: `rsync_from_ncbi.pl: unexpected FTP path (new server?) for na`
	- To fix this, the `assembly_summary.txt` that is created from the `kraken2-build` command has to be fixed. This means:
	``` bash
		# change into the library affected. Here it is in the bacteria
		# there should be a file named: assembly_summary.txt
		awk -v FS='\t' '$20 != "na" {print $0}' assembly_summary.txt > new_assembly_summary.txt 
		cp new_assembly_summary.txt assembly_summary.txt
	```
### SILVA Databases
Download the necessary SILVA Ref database from https://www.arb-silva.de. If you have specific targets of interest that you wish to confirm the presence of then you can specifically download just those organisms using the browser: https://www.arb-silva.de/browser/. An example image is shown below:
![Pasted image 20221202171630](https://user-images.githubusercontent.com/33520829/205649694-d4609129-1e94-46af-8089-1a9814675c80.png)

Here, all sequences in the *Apicomplexa* phylum are in the cart, ready for download. 
Once downloaded, place the downloaded zipped folder in the folder of choice and de-compress it. **The full path to this database will be passed to the SSU_rRNA.py script.**
