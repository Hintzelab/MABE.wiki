[[images/BRAINS/MABE_BRAIN_SIMPLE.png]]

Brains are provided with input values (continuous values delivered from a world) and then run some process to produce output values. There is no limit to the methods employed by the process. A simply brain, for example, could ignore inputs and simply deliver fixed output values. More complex brains may use memory, run internal simulations or execute complex logic. When a brain is constructed, it is passed a number of inputs and number of outputs, which is determined by the world in which the brain will run. A brain must have at least as many inputs and outputs as the world in which it will run.

### Worlds / Brains
There is a wall between brains and worlds, such that, brains do not have information about the worlds they are running in. This separation is an important distinction as it ensures that any brain can be used in combination with world.

####Value Ranges
While inputs and output are continuous values, some brains or sub-brain units may work on inputs which are in a  different range. For example, Deterministic Gates in Markov Brains only work with binary input. In these cases the continuous value is converted by some predetermined rule (e.g. the bit() operation converts any value greater then 0 to 1 and all other values to 0). This type of conversion allows elements that require different types of input to coexist.<BR>
It is worth noting at this point that some worlds may be written in such a way that they deliver or expect values which are not within the range of a given brain. For example, think of a world that generates a positive score when organisms successfully add two positive integers. If a brain were used in this adding world that can only receive and deliver bit values, the brain would run, but would not be able to score points! 
###Brain Types

<DL>
<DT><a href="Brain-Markov"> Markov Brain</a>
<DD>Markov Brain are collections of gates (which behave like mini-brains).
<DT><a href="Brain-Wire"> Wire Brain</a>
<DD>Wire Brains are cellular automatons that approximate electrical current flowing though wires.
<DT><a href="Brain-Human"> Human Brain</a>
<DD>Human Brains ask a human for input. These can be very helpful when designing and debugging worlds.
</DL>

###Using Brains
As an end user, using brains should be as simple as reading parameters descriptions from the settings files and then setting parameters.
<BR><BR>
If you are writing a world, you will need to be familiar with a few brain functions.
<UL>
<LI>resetBrain() - clears any values set in a brain. Each brain defines it's own reset behavior. For example, in markov brains, the brain reset function also calls reset functions on each gate.
<LI>setInput(address, value) - sets an input, indexed by address, with value.
<LI>readOutput(address) - get the output value indexed by address.
<LI>update() - run the brains process.
</UL>
###Programming Brains
If you wish to write your own brain, you will need to be aware of a few more details.
<UL>
<LI>Brain Construction - brain constructors are generally used to a) localize parameters, b) set up elements of brains (i.e. if a brain has memory, a vector may be allocated at this time) and, c) set <a href="Archivists-aveFileColumns"> aveFileColumns</a>
</UL>
###Brain Variables
<UL>
<LI>dataMap - a <a href="DataMap"> DataMap</a> used to store data for output
<LI>recordActivity - if true, record activity from this brain (i.e. current state at each update)
<LI>recordActivityFileName - if recordActivity then save to this file
<LI>nrInNodes - number of input nodes
<LI>nrOutNodes - number of output nodes
<LI>aveFileColumns - a list of columns of values that are interesting (as determined by each derived brain type). Used by Archivist when writing ave files.
</UL>
###Brain Interface
<DL>

<DT>void update()
<DD>run one update on this brain

<DT>void setInput(const int& nodeAddress, const double& value)
<DD>set the value of input node "nodeAddress" to "value"

<DT>double readInput(const int& nodeAddress)
<DD>return the value of input node "nodeAddress"

<DT>double readOutput(const int& nodeAddress)
<DD>return the value of output node "nodeAddress"

<DT>void setNode(const int& nodeAddress, const double& value)
<DD>set value of node "nodeAddress" to "value"

<DT>double ReadNode(const int& nodeAddress)
<DD>return the value of node "nodeAddress"

<DT>vector<double> ReadAllNodes(const int& nodeAddress)
<DD>return nodes vector

<DT>void inline resetOutputs()
<DD>set all output nodes to 0

<DT>void inline resetBrain()
<DD>reset nodes (set to 0), this is usually overridden by derived brains and used to reset other brain elements (e.g. in <a href="Brain-Markov">Markov Brains</a>, each gate has a reset method. In particular, in Neuron Gates, this resets the gates charge)

<DT>string description()
<DD>returns a description of this brain in it's current state (which may include calling on brain units, such as markov brain gates)

<DT>shared_ptr<AbstractBrain> makeBrainFromGenome(shared_ptr<AbstractGenome> _genome)
<DD>given a genome, returns a brain.

<DT>void initalizeGenome(shared_ptr<AbstractGenome> _genome)
<DD>This method is overridden by derived brain classes in order to prepare brains (e.g. in <a href="Brain-Markov">Markov Brains</a>, this inserts start codons, in <a href="Brain-Wire">Wire Brains</a>, this randomly fills the genome with the correct ratio of wire (1) and empty (0) space)

<DT>vector<string> getStats()
<DD>looks up relevant data (as determined by each derived brain type) and returns a list of key/value pairs

<DT>virtual void inline setRecordActivity(bool _recordActivity)
<DD>sets recordActivity to _recordActivity. if recordActivity == true, record activity from this brain (i.e. current state at each update)

<DT>virtual void inline setRecordFileName(string _recordActivityFileName)
<DD>sets the output file for recorded activity

<DT>int allNodesToBitToInt()
<DD>converts the value of each value in nodes[] to bit and converts the bits to an int useful to generate values for lookups, useful for caching (i.e. if using deterministic brains, this generates a lookup value to the input->output cach table.)
</DL>