[[images/BRAINS/MABE_BRAIN_WIRE.png]]
### Wire Brains<BR>
Wire Brains are cellular automatons that approximate electrical current flowing through wires. Inputs are delivered to the wire brain by setting 'input' cells to a charged state. Some number of brain updates are run during which the charge radiates through the brain. Output cells are observed and determine the brain's output.
The figure above shows a 2 dimensional (flat) wire brain with 2 inputs, 2 outputs, and 1 hidden node. Wire Brains are usually 3 dimensional (cubes or rectangles) which allows for more processing power and allows for more room for inputs, outputs, and hidden node connects.

*** While we have run a number of tests using Wire Brains, please note that the Wire Brain code is very experimental, and has not been rigorously tested.  Use at your own risk.
### Building Wire Brains
There are 3 ways to build a wire brain
<DL>
<DT>build from genome using bitmap encoding
<DD>the genome is converted directly into a wire brain. A 1 in the genome translates to wire, and a 0 to empty space. This method is best used with <a href="Genomes#genome-parameters">genomes</a> with alphabet size 2.
<DT>build from genome using wiregenes encoding
<DD>the genome is scanned for start codons which are converted into different types of wire genes
<UL>
<LI>simpleWire - gene adds a straight line of wire (defined by a source and a direction) to the brain
<LI>squiggleWire - gene adds a "squggle" wire (defined by a source and a list of directions) to the brain
<LI>wormhole - gene adds a worm hole (defined by two locations) which connects 2 locations at if they were neighbors
</UL>
<DT>build genome from a vector of bits(bool)
<DD>the vector is used to create the brain using a method like bitmap encoding.
</DL>

### Additional Options
<DL>
<DT>allow negative charge
<DD>Wire brains can be setup to allow negative charges. In this case, inputs can deliver positive or negative change. To determine if a cell becomes changed, the charge of the neighbors is summed.
<DT>longer decay
<DD>take 2 or more brain updates to decay
</DL>
<H3> Wire Brain Parameters</H3>
see settings file.

### Wire Brain Variables
Wire Brains inherit the variables from [Brains](Brains#brain-variables) and have the following additional variables

<UL>
<LI>width, depth, height - size of the brain
<LI>nodesAddresses, nodesNextAddresses - lists of which cells connect to the input and output nodes
<LI>allCells - list of the state of all cells in the brain
<LI>nextAllCells - used during a brain update
<LI>wireAddresses - list of addresses of cells which are not empty
<LI>neighbors - for every cell in wireAddresses, list of neighbors who are not empty.
<LI>connectionsCount - number of connections in the brain
</UL>