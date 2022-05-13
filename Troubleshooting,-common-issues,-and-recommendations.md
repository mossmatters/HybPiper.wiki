## 1.0 Target file

### 1.1 Creating a target file tailored for your study

Bioinformatic sequence recovery for universal target-capture bait kits can be [substantially improved](https://github.com/chrisjackson-pellicle/NewTargets) by appropriate tailoring of target files to the group under study. If you have poor gene recovery for many samples, you may want to extract the best sequences at each gene and add them to your target file. Rerunning HybPiper with this new set of targets should improve recovery for many samples. 

#### 1.1.1 Angiosperms353

Here are some suggestions if you are using the Angiosperms353 Universal Probes for flowering plants:

- Use the "mega353" curated target file [available here].
- Search for close representative sequences in the [Kew PAFTOL Tree of Life Explorer](https://treeoflife.kew.org/specimen-viewer)
- Run HybPiper with distantly related targets and extract coding sequences from the best samples. Add these to the target file and re-run HybPiper for the samples with low recovery.

### 1.2 Target files with low-complexity sequences: troubleshooting

*ToDo*

## 2.0 Read mapping

### 2.1 BWA vs BLAST/DIAMOND

*ToDo*