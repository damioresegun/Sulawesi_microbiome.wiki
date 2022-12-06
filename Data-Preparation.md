This page will take you through the different scripts and functions that covers initial parsing, demultiplexing and adapter removal from the basecalled Nanopore reads.
## Pre-Checks
```mermaid
flowchart LR
	b1[User options] 
	b2{Reads: \ndscDNA \nand/or \nDNA}
	b3{Transcriptome: \ncreate \nor provided}
	b8{Demultiplexer:\n Qcat or Guppy}
	b10[Choice]
	b5{Transcript \nreads and \nadapters?}
	b9[Ask user to \nprovide reads \nand adapters]
	b7([End])
	b11[Pass choice to Demultiplexing workflow]
b1 --> b2
b2 --dscDNA--> b3
b2 --DNA--> b8
b3 --create--> b5
b3 --provided--> b8
b5 --No--> b9
b5 --Yes--> b8
b9 --> b7
b8 --> b10
b10 --> b11
linkStyle 0 stroke: #008000
linkStyle 1 stroke: #008000
linkStyle 2 stroke: #008000
linkStyle 3 stroke: #008000
linkStyle 4 stroke: #008000
linkStyle 5 stroke: #ff0000
linkStyle 6 stroke: #008000
linkStyle 7 stroke: #ff0000
linkStyle 8 stroke: #008000
linkStyle 9 stroke: #008000
```
- The script checks the user inputs to determine which steps of the pipeline to use
- Check are done for:
	- If the user wants to create a transcriptome
		- If so, check if appropriate reads are provided
			- If not provided, stop the script and ask the user to provide reads
		- If not created, does the use provide a previously generated transcriptome
			- If so, continue the script
			- If not, stop the script and ask the use to provide the transcriptome
	- If the use provides appropriate references (DNA and/or cDNA)
		- If so, proceed
		- If not, stop the script and ask the user to provide the necessary reference genomes/transcriptomes
	- If the use chooses to make a transcriptome, does the user also provide adapters?
		- If so, proceed
		- If not, stop the script and ask the user to add the adapters
	- If the the entry file is the appropriate sequence type
	- If all checks are passed
- Additionally, checks are done to determine the demultiplexer choice given by the user
	- Where the user chooses `qcat`, the sequencing kit is checked. If the kit provided is `NBD104`, `NBD103/` is also added
	- Where `guppy` is the chosen demultiplexer, `SQK` and `EXP` are added to the sequencing kit and expansion kit respectively
- Checks are also done to determine if the user wants to carry out filtering
	- If so, checks are done for the length and quality threshold provided
	- Checks are also done for the Bracken length thresholds which must be at least the length of the length filters provided by the user
## Demultiplexing and Filtering
```mermaid
flowchart LR
subgraph Demultiplexing and Filtering
	d1[Demultiplex \nbasecalled reads] 
	d2[(Zipped \ndemultiplexed \nreads)]
	d3[Filter for \nlength and \nquality]
	d4[Rename files]
	d5[(Filtered \ndemultiplexed \nreads)]
	d6[AssemblyStats \nand FastQC \noutputs]
end
subgraph Functions in Preprocessing.py
	p1[demultip: do \ndemultiplexing]
	p2[dna_filter: calls filt_qc \nto filter DNA \nand format output]
	p3[cdna_filter: calls filt_qc \nto filter DNA \nand format output]
	p4[filt_qc: do filtering \nusing Nanofilt]
	p5[run_QC: QCs reads \nwith NanoStat, \nNanoQC and FastQC]
end
subgraph Functions in Tools.py
	t2[zipFiles: zips files]
end
d1 --> d2
d2 --> d3
d3 --> d4
d4 --> d5
d2 -...-> d6
d5 -...-> d6
p1 -.-> d1
p5 -.-> d2
p2 -.-> d3
p3 -.-> d3
p5 -.-> d5
p4 --> p2
p4 --> p3
t2 -.-> d2
linkStyle 0 stroke: #008000
linkStyle 1 stroke: #008000
linkStyle 2 stroke: #008000
linkStyle 3 stroke: #008000
linkStyle 4 stroke: #008000
linkStyle 5 stroke: #008000
linkStyle 6 stroke: #ff6600
linkStyle 7 stroke: magenta
linkStyle 8 stroke: #1e90ff
linkStyle 9 stroke: #996600
linkStyle 10 stroke: magenta
linkStyle 11 stroke: #9bddff
linkStyle 12 stroke: #9bddff
```