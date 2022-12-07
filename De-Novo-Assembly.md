Here the major step involves the generation of a *de novo* metagenome using Flye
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
- `NanoMetaPipe.py` calls the `run_flye` function that is in the `Tools.py` script
- The `run_flye` function uses metaFlye to carry out genome assembly by taking in:
	- extracted unaligned reads (after decontamination)
	- the number of threads
	- the output directory
- An example command is:
```bash
# example flye command
flye --nano-raw unaligned_reads.fastq --out-dir path/to/output/denovo --threads threads --meta
```
- Quality assessment of the generated metagenome is carried out using `Assembly-stats` and `metaquast`
- The `run_AssemStats` function and the `raw_Quast` function are also present in the `Tools.py` script. Example commands for them are:
```bash
# example command for assembly-stats
assembly-stats path/to/metagenome.fasta > path/to/output/stats/genome_stats.txt
# example command for metaquast
metaquast -t threads path/to/metagenome.fasta -o path/to/output/stats/quast -f --circos --blast-db path/to/ncbiDB --gene-finding
```

### Known Issues
- The pipeline only makes raw metagenomes at this time, no polishing or correction is being carried out
- As such, if you wish to proceed to polish and correct, 4x rounds of Racon and 1x round of medaka should be helpful
- Where you have access to matched Illumina short reads of the metagenomic community, correction may also be attempted with Pilon
- However, **this has not been extensively tested during development**, so it is unknown how this would actually interact
- **MetaQuast** may not necessarily always work as intended due to a lack of certain modules from default installation of the Quast package.
	- However, if you choose to, you may install additional modules for BUSCO and more