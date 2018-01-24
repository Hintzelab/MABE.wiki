Genome handlers provide a standardized method to interact with different types of genomes.

### What is a Genome Handler?
A genome handler can be though of as a read head on a tape recorder. A genome handler points to a site in a genome. If you ask a genome handler to write data, it will write to that location and advance to the next site. The same is true if you ask the genome handler to read a value.

### Genome Handler state
In addition to pointing to a site in a genome, a genome handler has 3 additional properties which make up the genome handlers state.
<UL>
<LI>read direction - the genome handler can be set to read forward or backwards. The read direction can be changed by calling setReadDirection().
<LI>EOG - End of Genome. If the genome handler passes the end of the Genome, the EOG flag will be set to true.
<LI>EOC - End of Choromosome. If the genome handler passes the end of a chromosome, the EOC flag will be set to true. (Note that what exactly a chromosome is, is defined by a genome).
</UL>

### Genome Handler Interface

##Create a Genome Handler
assuming that we have &lt;shared_ptr&gt; genome
<pre>auto genomeHandler = genome->newHandler(genome, true);</pre>
will create a handler pointing to the first site in genome (note: unfortunately we must pass genome into the function so that the handler can have a shared pointer to its genome)

<pre>void resetEOG()</pre>
reset End of Genome flag.
<pre>void resetEOC()</pre>
reset End of Chromosome flag.
<pre>void setReadDirection(bool _readDirection)</pre>
set the read direction where true = forward, false = backwards.
<pre>void toggleReadDirection()</pre>
reverse the read direction.
<pre>void resetHandler()</pre>
if read direction is forward, point handler at first site in genome. If read direction is backwards, point genome handler at last site in genome.
<pre>void resetHandlerOnChromosome()</pre>
if read direction is forward, point handler at first site in current chromosome. If read direction is backwards, point genome handler at last site in current chromosome.
<pre>readInt(int valueMin, int valueMax, int code = -1, int CodingRegionIndex = 0)</pre>
read one integer from the genome between valueMin and valueMax. Lets say you wanted to get a gate input value from the genome. Lets say that the number of bits per input was set to 8. This would mean that you need an 8 bit number (0 to 255). If you were reading from a genome with alphabet size 2 (bits), you would need 8 sites to generate value. for more about this <a href="Genome-Value-Conversions">click here</a>.
<pre>readDouble(double valueMin, double valueMax, int code = -1, int CodingRegionIndex = 0)</pre>
read one double (continuous value) from the genome. This will read one site from the genome and "scale it" to it to fit in (valueMin,valueMax). for more about this <a href="Genome-Value-Conversions">click here</a>.
<pre>void writeInt(int value, int valueMin, int valueMax)</pre>
write a value to the genome. in addition to the value you wish to write, you must also provide the possible range of that value. valueMin and valueMax are used to determine the number of sites in the genome needed to hold the value. for more about this <a href="Genome-Value-Conversions">click here</a>.
<pre>vector&lt;vector&lt;int>> readTable(pair&lt;int,int> tableSize, pair&lt;int,int> tableMaxSize, pair&lt;int,int> valueRange, int code = -1, int CodingRegionIndex = 0)</pre>
use readInt() to read values from the genome and assemble a table. The table will have size determined by table size, but will "reserve" space for a table of tableMaxSize so that if the table grows in the future, the values associated with the cells of the smaller table will stay constant. valueRange determines the range of the values to be placed in each cell.
<pre>void advanceIndex(int distance = 1)</pre>
advance index moves the handler distance positions (default 1 position). The direction is determined by read direction.
<pre>void copyTo(shared_ptr<Handler> to)</pre>
copy this genome handler to "to"
<pre>bool atEOG()</pre>
return the state of the EOG flag.
<pre>bool atEOC()</pre>
return the state of the EOC flag.
<pre>void printIndex()</pre>
print the state of this genome handler
<pre>bool inTelomere(int length)</pre>
return true if genome handler is within length distance of the end of the chromosome (or beginning if read direction is backwards.)
<pre>void randomize()</pre>
move the handler to a random location
