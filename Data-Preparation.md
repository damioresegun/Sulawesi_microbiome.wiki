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
## Demultiplexing
```mermaid
flowchart LR
d1[Demultiplex \nbasecalled reads] 
d2[(Zipped \ndemultiplexed \nreads)]
d3[Filter for \nlength and \nquality]
d4[Rename files]
d5[(Filtered \ndemultiplexed \nreads)]
d6[AssemblyStats \nand FastQC \noutputs]
d1 --> d2
d2 --> d3
d3 --> d4
d4 --> d5
d2 -...-> d6
d5 -...-> d6
linkStyle 0 stroke: #008000
linkStyle 1 stroke: #008000
linkStyle 2 stroke: #008000
linkStyle 3 stroke: #008000
linkStyle 4 stroke: #008000
linkStyle 5 stroke: #008000
```
## Adapter Removal and Filtering
