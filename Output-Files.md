Wile MABE runs it generates data related to each organism. This data is periodically saved by an [archivist](archivist) in csv format output files. In addition, depending on the modules and setting in use, non-archivist data files may be saved. The names of files saved by archivists follow certain rules:

### pop.csv
**pop.csv** contains population averages for a subset of data at various time points. The data saved to the pop.csv file are automatically determined by MABE (each component of MABE tells the Archivist what data they think is interesting). This file provides a curated view of the evolving population over time.<BR><BR>
### max.csv
**max.csv** contains data related to the single organism in the population with the highest "score" (as determined by the <a href="Optimizers">optimizer<a>) at various time points. This file lets you see, in detail, how the best organisms are doing over time.
### LOD_data.csv
**LOD_data.csv** is similar to max.csv, but contains data related to organisms on the line of decent (the collection of progenitors resulting in the current population) of an asexual population. For more on LOD see [LODwAP](Archivists#line-of-descent-with-aggressive-pruning-lodwap).
### LOD_organisms.csv files
**data files** contains data related to the single organism (depending on the [archivist](archivist) and settings being used).<BR><BR>
**organims files** genome files contain the genomes for either all organisms a population, or some subset (depending on the [archivist](archivist) and settings being used).<BR><BR>
**snapshot_data and snapshot_organism files** these files are produced if you have switched on writeSnapshotDataFiles and/or writeSnapshotGenomeFiles in the default archivist. These files contain data and/or genomes for all organisms in the population.
</DL> 

### Line of Decent vs. Snapshot and Snapshot with Delay files
the Line of Decent with Aggressive Pruning (LODwAP) Archivist produces file with this format:
<pre> data.csv   genome.csv</pre>
In these files, each line relates information about the organism on the line of decent for the listed update. LODwAP assumes that speciation is not occurring (for more on this, see: <a href="Archivists">archivists<a>).
<BR><BR>
Snapshot and Snapshot with Delay (SSwD) files have this format:
<pre>
data_0.csv       data_30.csv     genome_20.csv
data_10.csv      genome_0.csv    genome_30.csv
data_20.csv      genome_10.csv
</pre>
the number in the name of each of these files tells you the update that the data in that file relates to. (i.e. genome_20.csv contains genomes from organisms alive at update 20.)
### Other Files
Various parts of MABE output their own files. These are managed by their related part. Here are some examples:
<UL>
<LI><a href="Brain-Wire">Wire Brains<a> can record the state of a wire brain which displays how current flows thought the brain
<LI><a href="World-Berry">Berry World<a> can record the state of the world which can help define the strategy organisms are using.