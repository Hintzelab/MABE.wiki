Genomes are lists of values which can be read from, written to, mutated and recombined. All genome types share some common characteristics

genomes have a alphabet size. This is the base of the genome. A bit genome has alphabet size 2. A byte genome has alphabet size 8. Biological genomes ave an alphabet size of 4 (ATCG). It is possible to set the alphabet size to any value (that the computer can handle).

genomes have a site type. The type of the site defines how the computer will represent this genome in memory. A genome with alphabet size 2 will behave the same if its sites are chars (bytes), bools (bits), or integers. The alphabet size must be less than or equal to the greatest number that can be represented by the chosen type.

Genomes all provide methods to produce mutated copies from single or multiple parents.

<H3>Genome Types</H3>
<DL>
<DT><a href="Genome-Circular">Circular Genome</a>
<DD>a simple genome constructed from a single circular chromosome
<DT><a href="Genome-Multi">Multi-Genome</a>
<DD>a genome with one or more non-circular chromosomes which can be multi ploidy
</DL>

<H2>Using Genomes in Code:</H2>

<H3>Genome Handlers</H3>
<a href="Genome-Handlers">Genome Handlers</a> are created by genomes upon request. A genome may have multiple genome handlers at the same time. Genome Handlers are used to interact with the Genome which created them (reading, writing, etc). In addtion to allowing random access to genomes, genome handlers standardize the interface between genomes and the rest of the code.
<H3>Mutations</H3>
Different types of genomes allow different methods of mutation. Provided here is a summary of common mutation methods. Different genome types may provide different mutation options.
<UL>
<LI>Point Mutation - a single site in the genome is selected and it's value is randomized.
<LI>Insertion Mutation - one or more sites is inserted into the genome at a random location. The values of these sites are randomized.
<LI>Copy Mutation - a section of the genome is selected, copied and inserted at a random location in the genome.
<LI>Deletion Mutation  - a section of the genome is selected and deleted.
</UL>
<H3>Make Mutated Offspring</H3>
Genomes can produce offspring (copies with mutation) asexually (from one parent) or sexually (from many parents).<BR><BR>
When asexual reproduction is invoked the parent genome is copied and then mutations re applied to the copy.<BR><BR>
When sexual reproduction is invoked then either crossover or recombination is used.<BR>
<UL>
<LI>If the parent genomes are single ploidy then crossover will be performed between the parent chromosomes to produce the child genome which will then be subjected to mutation.<BR>
<LI>If the parents are multi ploidy then recombination will be used. That is each parent will use crossover to product a new version of each of it's own chromosomes. The child genome will be the collection of all of the resulting chromosomes. The child genome will then be subjected to mutation.
</UL>
<H3>Genome Parameters</H3>
<UL>
<LI>genomeType - type of genome being used
<LI>genomeAlphabetSize - the number of diffrent values possible in a single site of the genome
<LI>genomeSitesType - the data structure being used by MABE to store sites. This can be bool, char, int or, double.
</UL>
<H3>Genome Variables</H3>
<UL>
<LI>dataMap - a <a href="DataMap">DataMap</a> used to store data for output
<LI>genomeFileColumns - a list of columns used by the archivist when writing genomes to file
<LI>aveFileColumns - a list of columns of values that are interesting (as determined by each derived genome type). Used by Archivist when writing ave files.
</UL>
<H3>Critical Genome Interface</H3>
<DL>
<DT><pre>shared_ptr&lt;AbstractGenome> makeLike()</pre>
<DD>returns a genome like this genome. Sites are not copied, which saves some time.
<DT><pre>shared_ptr&lt;AbstractGenome::Handler> newHandler(shared_ptr&lt;AbstractGenome> _genome, bool _readDirection = true)</pre>
<DD>returns a handler to this genome. The genome used to call new handler should be the same genome passed in the arguments list. The handler is initialized to be pointing to the first site of the genome and !EoG, !EoC. _readDirection true indicates that this handler is reading forward, false would indicate reading backward and to initialize the handler to the last site in the genome.
<DT><pre>double getAlphabetSize()</pre>
<DD>return alphabetSize
<DT><pre>void copyFrom(shared_ptr&lt;AbstractGenome> from)</pre>
<DD>copy the genome from to this genome
<DT><pre>void fillRandom()</pre>
<DD>fill this genome with random values bounded by 0 and alphabetSize
<DT><pre>string genomeToStr()</pre>
<DD>convert this genome to a string
<DT><pre>void printGenome()</pre>
<DD>print this genome to the terminal. used for debugging
<DT><pre>void loadGenomeFile(string fileName, vector&lt;shared_ptr&lt;AbstractGenome>> &genomes)</pre>
<DD>load all genomes in "fileName" into genomes
<DT><pre>shared_ptr&lt;AbstractGenome> loadGenome(string fileName, string key, string value)</pre>
<DD>call loadGenomeFile() and then return the genome that matches the key/value pair commonly the keys will be update (in the case of an LOD genome file) or (ID in the case of a snapshot file)
<DT><pre>bool isEmpty()</pre>
<DD>return true if the number of sites in this genome is == 0
<DT><pre>void mutate()</pre>
<DD>apply mutations to this genome. The type of mutations is determined by the derived class. Generally the values that determine the amount of mutation will be maintained by a <a href="ParametersTable">ParametersTable</a>.
<DT><pre>shared_ptr&lt;AbstractGenome> makeMutatedGenomeFrom(shared_ptr&lt;AbstractGenome> parent)</pre>
<DD>return a new genome which is a mutated copy of the parent
<DT><pre>shared_ptr&lt;AbstractGenome> makeMutatedGenomeFromMany(vector&lt;shared_ptr&lt;AbstractGenome>> parents)</pre>
<DD>create a new genome which is the result of either direct crossover of the parents genomes (in the case of mono-ploidy) or recombination (in the case of multi-plodiy). Generally for multi-plodiy the number of parents must match the ploidy. Mutation is then applied to the new genome and the genome is returned
<DT><pre>int countSites()</pre>
<DD>return the number of sites in this genome
<DT><pre>vector&lt;string> getStats()</pre>
<DD>looks up retentive data (as determined by each derived genome type) and returns a list of key/value pairs
<DT><pre>void recordDataMap()</pre>
<DD>used to add data to this genomes dataMap
</DL>