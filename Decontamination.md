## Workflow
```mermaid
flowchart LR
subgraph Alignment
	al0[Filtered demultiplexed reads]
	al1{DNA or \ncDNA reads?}
	al2[Align vs DNA ref]
	al3[Align vs cDNA]
	al4[Flagstat BAM]
	al5[(Unaligned \nreads)]
	al6[de novo assembly workflow]
end
subgraph Functions in DNA_processing.py 
	dp1[align: index \nand align \nreads vs ref]
	dp2[DNA_align: calls \nalign func. \nto align DNA reads]
	dp3[cDNA_align: make/align \ntransciptome vs \ncDNA reads]
end
al0 --> al1
al1 --DNA--> al2
al1--cDNA-->al3
al2-.->al4
al2 --> al5
al3 --> al5
al5 --> al6
dp2 -..-> al2
dp3 -..-> al3
dp1 --> dp2
linkStyle 0 stroke: #008000
linkStyle 1 stroke: #008000
linkStyle 2 stroke: #008000
linkStyle 3 stroke: #008000
linkStyle 4 stroke: #008000
linkStyle 5 stroke: #008000
linkStyle 6 stroke: #008000
linkStyle 7 stroke: #8b4513
linkStyle 8 stroke: #ff1493
linkStyle 9 stroke: #14fff6
```
## Alignment