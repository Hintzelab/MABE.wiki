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

<H3>Mutations</H3>
Different types of genomes allow different methods of mutation. Provided here is a summary of common mutation methods. Different genome types may provide different mutation options which can be seen the settings_organism.cfg file.
<UL>
<LI>Point Mutation - a single site in the genome is selected and it's value is randomized.
<LI>Insertion Mutation - one or more sites is inserted into the genome at a random location. The values of these sites are randomized.
<LI>Copy Mutation - a section of the genome is selected, copied and inserted at a random location in the genome.
<LI>Deletion Mutation  - a section of the genome is selected and deleted.
</UL>
<H3>Making Offspring Genomes</H3>
Genomes can produce offspring (copies with mutation) asexually (from one parent) or sexually (from many parents).<BR><BR>
When asexual reproduction is invoked the parent genome is copied and then mutations are applied to the copy.<BR><BR>
When sexual reproduction is invoked then either crossover or recombination is used and then mutations are applied.<BR>
<UL>
<LI>If the parent genomes are single ploidy then crossover will be performed between the parent chromosomes to produce the child genome which will then be subjected to mutation.<BR>
<LI>If the parents are multi ploidy then recombination will be used. That is each parent will use crossover to product a new version of each of it's own chromosomes. The child genome will be the collection from all of the resulting chromosomes.
</UL>

<H2>Using Genomes in Code:</H2>

<H3>Genome Handlers</H3>
<a href="Genome-Handlers">Genome Handlers</a> are created by genomes upon request. A genome may have multiple genome handlers at the same time. Genome Handlers are used to interact with the Genome which created them (reading, writing, etc). In addition to allowing random access to genomes, genome handlers standardize the interface between genomes and the rest of the code. Any module that works will genomes will likely do so through a handler.
<H4>Create a Genome Handler</H4>
assuming that we have shared_ptr<AbstractGenome> genome
<pre>auto genomeHandler = genome->newHandler(genome, true);</pre>
will create a handler pointing to the first site in genome
(note: unfortunately we must pass genome into the function so that the handler can have a shared pointer to its genome)

<H4>Write to a Genome Handler</H4>
This will read an int from the genome in the range of [0,10] and advance the handler on the genome
<pre>aut value = genomeHandler->readInt(0, 10);</pre>
This will read a doublefrom the genome in the range of [-1.5,2.0) and advance the handler on the genome
<pre>aut value = genomeHandler->readDouble(-1.5, 2.0);</pre>

<H4>Read from a Genome Handler</H4>
This will write a 3 to the genome in the range of [0,10,3] and advance the handler on the genome
<pre>aut value = genomeHandler->writeInt(0, 10, 3);</pre>
This will write .23 to the genome in the range of [-1.5,2) and advance the handler on the genome
<pre>aut value = writeDouble->readDouble(-1.5, 2.0,0.23);</pre>

for now, if you need additional genome handler options, check out the genomes .h file or contact us for help!