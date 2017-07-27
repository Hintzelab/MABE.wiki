MABE generates csv formatted output files

### ave.csv and dominant.csv
**pop.csv** and **max.csv** contain "real time" information. That is, they contain raw data with the state of a population at the time when data was recorded.<BR><BR>
**pop.csv** contains data with the population averages for various values (indicated by MABE modules or by the [Archvist](Archivists). The contents of the file are ordered by update. The data saved to the pop.csv file are automatically determined by MABE (each component of MABE tells the Archivist what data they think is interesting). If you wish to display a different set of data in pop.csv you can change this with the <a href="Archivists">archivist<a> parameter "aveFileColumns". The data in ave.csv must be average-able (i.e. a list of actions the organism takes while in a world can not be written to ave.csv) <BR><BR>
**max.csv** contains all statistics related to the single organism in the population with the highest "score" (which is determined by the <a href="Optimizers">optimizer<a>. If more then one organism shares the highest score, then one is chosen at random. The contents of the file are ordered by update.
### data and genome files
<DL>
<DT>data files
<DD>data files contain the same information as the max.csv files but do so for either all organisms in a population or some subset (depending on the <a href="Archivists">archivist<a> and settings being used).
<DT>genome files
<DD>genome files contain the genomes for either all organisms a population, or some subset (depending on the <a href="Archivists">archivist<a> and settings being used).
<DT>snapshotData and snapshotGenome files
<DD>these files are produced if you have switched on writeSnapshotDataFiles and/or writeSnapshotGenomeFiles in the default archivist. These files contain data and/or genomes for all organisms in the population.
</pre>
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