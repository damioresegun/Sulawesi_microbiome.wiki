## Workflow
```mermaid
flowchart LR
subgraph Kraken/Bracken
	kb0[Metagenomes]
	kb01[Unaligned Reads]
	kb1{cDNA or DNA}
	kb2{Assembly or Reads}
	kb3[Kraken taxonomic classification]
	kb4[Bracken re-estimation]
end
subgraph Functions in Tools.py
	t7[krakBrak: do kraken \nand bracken for reads \nand assembly]
end
kb0 --> kb1
kb01 --> kb1
kb1 --cDNA--> kb2
kb1 --DNA--> kb2
kb2 --Assembly--> kb3
kb2 --Reads--> kb3
kb3 --> kb4
t7 -..-> kb3
t7 -..-> kb4
linkStyle 0 stroke: #008000
linkStyle 1 stroke: #008000
linkStyle 2 stroke: #008000
linkStyle 3 stroke: #008000
linkStyle 4 stroke: #008000
linkStyle 5 stroke: #008000
linkStyle 6 stroke: #008000
linkStyle 7 stroke: #ed9121
linkStyle 8 stroke: #ed9121
```
## Reads

## Assemblies