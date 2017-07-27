[[images/BRAINS/MABE_BRAIN_MARKOV.png]]

Markov Brains are collections of gates (which in turn are mini-brains).
Usually, in a single Markov Brain update, all of the brains gates are run in parallel; Gates read from Nodes and write to Nodes Next.

### MARKOV BRAIN GATES
[[images/BRAINS/MABE_BRAIN_MARKOV_GATE.png]]

Gates have inputs and outputs which connect to brain nodes. Like Brains, gates read inputs, process the inputs and produce outputs. Gates can have arbitrary numbers of inputs and outputs, which will be defined by the gate type.

### MARKOV BRAIN GATE TYPES
Markov Brains are collections of gates. The gates within a single brain may be of different types. User defined gates can be added trivially.
<DL>
<DT>Deterministic Gate
<DD>uses an internal look up table to translate binary inputs to binary outputs.

<DT>Probabilistic Gate
<DD>uses an internal  look up table to convert binary inputs to semi random binary outputs (based on internal probabilities).

<DT>Trit Deterministic Gate
<DD>like deterministic gate, but inputs; and outputs can also be -1

<DT>Genetic Programming Gate
<DD>preforms math operations on inputs (+ or - continuous value) to generate outputs (+ or - continuous value)

<DT>Threshold Gates
<DD>accumulates binary inputs until threshold is reached, than delivers 1 to output.

<DT>Neuron Gates (more complex threshold gate)
<DD>accumulates input values (charge) until threshold (+ or - continuous value) is reached, than deliver output value (+ or - continuous value).

<DT>Void Gate
<DD>Like Deterministic gates, but includes a user defined error rate. When an error occurs, one output is set to 0 (this may result in the original output).

<DT>Fixed Epsilon Gates
<DD>Like Deterministic gates, but includes a user defined error rate. When an error occurs, the input value is changed so a different set out outputs is delivered from the gates internal lookup table.
</DL>

### Markov Brain Parameters
see settings file.

### Markov Brain Variables
Markov Brains inherit the variables from [Brains](Brains#brain-variables) and have the following additional variables

<UL>
<LI>gates - list of gates in this brain
<LI>GLB - a Gate List Builder (builds the gates list - e.g. converts a genome into gates)
</UL>

