Before we get into details, there are some broad classifications that are useful to understand.

###Single vs. Multi Organism
<DL>
<DT>Worlds that evaluate one organism at a time
<DD>These worlds are simple. The world is passed a single organism, evaluates this organism and returns its score(s).
<DT>Worlds that evaluate multiple organisms at the same time
<DD>These worlds evaluate multible organisms concurently. The level of interactivity between organisms will in large part determine the complexity. Consider the following scale:
<UL>
<LI>simple - during a world update each organism is updated once (in a random order). Organisms can not sense one another, but they may interact by changing world state. The world state is updated once per world update, after all organisms have updated.
<LI>more involved - during a world update each organism is updated once (in a random order). Organisms can sense and directly interact with one another (e.g. hunting, mating, etc). Between each organism evaluation the world is updated.
<LI>complex - the time that it takes to preform processing tasks in the brain and/or active tasks in world is taken into consideration. During a single brain update, an organisms brain may only partially update. Organism updates are managed by a scheduler which also determines when world events and archiving will occur. 
</UL>
</DL>
###Single vs. Multi Generation
<DL>
<DT>Worlds that evaluate organisms and generate scores
<DD>These worlds evaluate organisms to generate scores which are then used by an <a href="Optimizers">optimizer</a> to generate the next generation. These worlds are easy to work with as an archivst can simply be called between world evaluations.
<DT>Worlds with internal organism reproduction
<DD>These worlds manage reproduction and death. They may make use of scores (and even optimizers) but may also use other methods. Here are some examples:<BR>
<UL>
<LI>if an organism has collected a sufficient number of resources they will divide 
<LI>if two organisms co-locate and both have indicated a willingness to mate with some output pattern, an offspring will be generated
<LI>an organism will have a random probability to die biased on age
<LI>etc.
</UL>
These worlds are more involved as they will be responsible for managing more data and determining when to call an archivist.
</DL>
###requiredInputs and requiredOutputs
Worlds will deliver some number of inputs to brains, and will expect some number of outputs from brains. A world must define these values (in the constructor, in the required* functions, etc). When a brain is being built you can query the world to know how many input and output nodes the brain needs.

###minOrgsAllowed and maxOrgsAllowed
Worlds may be designed to take one or more organism when they run. minOrgsAllowed and maxOrgsAllowed define the range of population sizes compatible with a given world.

###Worlds
MABE base code includes some worlds. More will likely be added over time, and those that are here will also likely evolve.
<UL>
<LI>Test World - a simple world where organisms are rewarded for outputting ones.
<LI>Berry World - a grid based world with various food types. The food types rewards may be individually set as well as other features, such as the cost to switch between foods and the replacement rules for food.
<LI>SOF World - a simple world designed to test Survival of the Flattest (see Evolution of digital organisms at high mutation rates leads to survival of the flattest - http://www.nature.com/nature/journal/v412/n6844/abs/412331a0.html)
<LI> IPD - iterated prisoner's dilemma (see https://en.wikipedia.org/wiki/Prisoner%27s_dilemma)
<LI> NumeralClassifierWorld - a world designed to evolve brains capable of classifying hand written numbers.
</UL>

###World parameters
<UL>
<LI>repeats - number of times to evaluate. The average of the evaluations determines score.
<LI>debug - if this is true (1) run world in debug mode (if available)
<LI>groupEvaluation - if true, evaluate population concurrently (allows organisms to interact (if available)
<LI>worldType - world to be used, [eg, Berry, NumeralClassifier, Test, IPD, SOF]
</UL>
###Evaluate Flags
Worlds are accessed though an Evaluate function. This function takes the following arguments. These argument are related to the parameters in the previous section.
<LI>groupEvaluation - some worlds evaluate an entire group at the same time, others evaluate every organism individually, and some worlds allow either behavior. Default false (solo evaluation), if true, evaluate organisms together. 
<LI>analyse - indicates to world that it should run it's analyse code (generally this consists of code that gathers more detailed and sometimes expensive statistics)
<LI>visualize - indicates to world that it should run it's visualize code (generally this consists of code that writes files which can be used for visualization tools, python, processing, etc.)
<LI>debug - indicates to world that it should run it's debug code (generally this consists of code that prints additional information to the screen in order to help with debugging worlds... particularly useful with human brain)
</UL>
###World Variables
<UL>
<LI>aveFileColumns - a list of columns of values that are interesting (as determined by each derived genome type). Used by Archivist when writing ave files.
</UL>
###World interface
<pre>void evaluate(vector&lt;shared_ptr&lt;Group>> group, bool groupEvaluation, bool analyse, bool visualize, bool debug)</pre>
evaluates organisms in a population. Usually (and be default) this calls runWorld. After running evaluate, organisms in groups should have values for their the score and/or Evaluation Matrix.
<pre>void runWorld(vector&lt;shared_ptr&lt;Group>> group, bool analyse, bool visualize, bool debug)</pre>
evaluate a group of organisms and set their score/evaluation matrix.
By default, when groupEvaluation is off, this function is called with a group with one organism and calls runWorldSolo with this single organism.
<pre>void runWorldSolo(shared_ptr&lt;Organism> org, bool analyse, bool visualize, bool debug)</pre>
evaluate a single organism and set it's score/evaluation matrix.
<pre>int requiredInputs()</pre>
return the number of inputs required by a world
<pre>int requiredOutputs()</pre>
return the number of outputs required by a world
<pre>int maxOrgsAllowed()</pre>
return the maximim number of organisms which can run concurrently by a world. -1 = no limit.
<pre>int minOrgsAllowed()</pre>
return the minimum number of organisms which can run concurrently by a world (i.e. a world that has implicit mateing may require at least 2 organisms to run). -1 = no limit.
