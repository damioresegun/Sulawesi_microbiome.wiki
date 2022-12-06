## Workflow
```mermaid
flowchart TD
subgraph Assembly
	al5[Unaligned reads]
	As1[de novo \nmetagenomic \nassembly]
	As2[Metagenomes]
	As3[metaQuast outputs]
	As4[AssemblyStats outputs]
end
subgraph Functions in Tools.py
direction TB
	t1[makeDirectory: checks and \nmakes a folder]
	t4[run_flye: metaflye \nde-novo \nassembly]
	t5[run_AssemStats: carry out \nassembly-stats \non fasta/q]
	t6[raw_Quast: carry out \nquast assessment \nof metagenomes]
end
t1 -..-> As1
al5 --> As1
t4 -..-> As1
As1 --> As2
t5 -...-> As2
t6 -...-> As2
As2 -..-> As3
As2 -..-> As4
linkStyle 0 stroke: #ff99ff
linkStyle 1 stroke: #008000
linkStyle 2 stroke: #daa520
linkStyle 3 stroke: #008000
linkStyle 4 stroke: #66cdaa
linkStyle 5 stroke: #cd6689
linkStyle 6 stroke: #008000
linkStyle 7 stroke: #008000
```
