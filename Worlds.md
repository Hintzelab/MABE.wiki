In the simplest terms, worlds evaluate organisms. Before we get into details, there are some broad classifications that are useful to understand.

### Single vs. Multi Organism
<DL>
<DT>Worlds that evaluate one organism at a time
<DD>The world is passed one organism at a time to evaluate. Organisms do not affect each other (i.e. a rat in a maze).
<DT>Worlds that evaluate multiple organisms concurrently
<DD>Organisms may or may not be able to sense one another, but even if they can not, they may interact by changing world state. Generally, during a world update, each organism is updated once (in a random order). It is also possible to run concurrent worlds such that during a single brain update, an organisms' brain may only partially update (in which case the world would need to include something like a scheduler which manages organisms updates, determines when world events and possibly archiving will occur.)
</DL>

### Single vs. Multi Generation
<DL>
<DT>Worlds that evaluate organisms and generate scores (generational worlds)
<DD>These worlds evaluate all of the organisms in a single generation. The results of the evaluation are then used by an <a href="Optimizers">optimizer</a> to create the next generation. These worlds are easy to work with as an archivst can simply be called between world evaluations.
<DT>Worlds with internal organism reproduction
<DD>These worlds manage reproduction and death. They may make use of scores (and even optimizers) but may also use other methods to initiate and manage reproduction and mutation. Here are some examples:<BR>
<UL>
<LI>if an organism has collected a sufficient number of resources they will divide 
<LI>if two organisms co-locate and both have indicated a willingness to mate with some output pattern, an offspring will be generated
<LI>an organism will have a random probability to die biased on age
<LI>etc.
</UL>
These worlds are more involved as they will be responsible for managing more data and determining when to call an archivist.
</DL>

### requirments
Worlds expect some number of populations (actually (Groups)[Group]) and that each of these groups have organisms with a certain number of genomes and brains. Worlds also expect that each brain will be able to accept a certain number of inputs and deliver a certain number of outputs. Worlds define these requirements with the requiredGroups() function. If you are using a world all you need to know is that MABE takes care of the details (while MABE is starting up, MABE asks the world for its requirements and then builds the Groups, genomes and brains to suit these requirements). If you are writing a world, you will need to write a requiredGroups() function.

### General World parameters
These are parameters which all worlds share.
<UL>
<LI>debug - if this is true (1) run world in debug mode (if available)
<LI>worldType - world to be used, [eg, Berry, NumeralClassifier, Test, IPD, SOF]
</UL>

### Worlds
MABE base code includes some worlds, more will be added over time, and those that are here will also likely evolve. Since each world is different, they each define their own parameters which you can see by looking at settings_world.cfg. Some examples of existing worlds:
<UL>
<LI>Test World - a simple world where organisms are rewarded for outputting ones.
<LI>Berry World - a grid based world with various food types. The food types rewards may be individually set as well as other features, such as the cost to switch between foods and the replacement rules for food.
<LI>SOF World - a simple world designed to test Survival of the Flattest (see Evolution of digital organisms at high mutation rates leads to survival of the flattest - http://www.nature.com/nature/journal/v412/n6844/abs/412331a0.html)
<LI> IPD - iterated prisoner's dilemma (see https://en.wikipedia.org/wiki/Prisoner%27s_dilemma)
<LI> NumeralClassifierWorld - a world designed to evolve brains capable of classifying hand written numbers.
<LI> WeedWorld- a world designed to evolve plants in order to study questions related to selfing/outcrossing and domestication/invasion.
</UL>

### Building Worlds
Worlds are called with the evaluate function. By default, evaluate will call evaluateSolo on each organism in the population. If your world only evaluates a single organism at a time, you can simply override evaluateSolo. If your world must evaluate more than one organism at a time then you will need to override evaluate.
<BR><BR>
Next, you need to decide if you're writing a generational world or if your world will manage reproduction internally.
<UL>
<LI>Generational World - in a generational world all that you need to need to do is make sure that a value to optimize is written into the data map of each organism. After each world evaluation, MABE will automatically create a new population and advance time (global::update).
<LI>Worlds with internal mating - in addition to evaluating the organisms in some way, these worlds must also manage populations, offspring ( which can be created with organism::makeMutatedOffspringFrom() ), global::update and when the archivist is called. Unlike, Generational Worlds, where MABE decides when global::update indicates that the run is done, in this type of world you control global::update, and so you will need to determine when to stop running. Once you're done, control will return to MABE, and global::update must be set, or the evolution loop will call evaluate again! This is not difficult though, as long as you are incrementing global::update, calls to archive will return a boolen value which will indicate if you are done.
</UL>

### Evaluate Flags
Worlds are accessed through an Evaluate function. This function takes the following arguments.
<UL>
<LI>analyse - indicates to world that it should run it's analyse code (generally this consists of code that gathers more detailed and sometimes expensive statistics)
<LI>visualize - indicates to world that it should run it's visualize code (generally this consists of code that writes files which can be used for visualization tools, python, processing, etc.)
<LI>debug - indicates to world that it should run it's debug code (generally this consists of code that prints additional information to the screen in order to help with debugging worlds... particularly useful when used with human brain)
</UL>

### requiredGroups()
When you write a world, you will design it to work with groups that have been formatted in a particular way (depending on what you need.) For example, a simple world may just require a single population where each organism has a brain. On the other hand, perhaps you are writing a world with predator and pray groups (wolfs and sheep?) where the predator groups require organisms with a brain, but the sheep group requires organisms with two brains (one for navigation and the other to run their little virtual stomachs). To communicate to the rest of MABE what sorts of groups your world needs, you will need to include a requiredGroups() function in your world.
<pre>
virtual unordered_map<string, unordered_set<string>> requiredGroups() {
	return { { groupName,{"B:"+ brainName+","+to_string(requiredInputs())+","+to_string(requiredOutputs())}} }; // default requires a root group and a brain (in root namespace) and no genome 
}
</pre>
This function returns a map of string to string with one entry per required group.

A group entry looks like:
<pre>
GROUPNAME,{B:BRAINNAME,#IN,#Out}

</pre>
A group entry may include one or more genomes and brains
<pre>
Sheep,{B:Head,3,5,B:Stomach,2,2,G:Stomach}
</pre>
Here a sheep group is defined to have organisms with two brains (Head and Stomach) and one genome (Stomach - which is probably used to determine some thing about how the stomach is defined in these sheep)

### popFileColumns 
<UL>
<LI>when writing a world, in the constructor you should set (see set <a href="Archivists-popFileColumns "> popFileColumns </a>). This list will tell the Archivist what values being generated by this world should be written to pop files.
</UL>
