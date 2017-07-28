MTrees are data structures that define mathematical functions.

One particularly useful aspect of MTrees is that they can be defined by and converted into strings.

Some Parameters will use MTrees so that the user can define complex behavior.

for example...
<pre>
optimizeValue = POW[1.05,DM_AVE[score]]
</pre>
... sets optimizeValue to 1.05 raised to the power of the score in the DataMap of the organism being evaluated.

another example...
<pre>
optimizeValue = (DM_AVE[score]*(10-DM_AVE[gates]))
</pre> 
... sets optimizeValue to the score in the DataMap of the organism being evaluated times 10 minus the number of gates in that organism (assumes that the organism has gates - i.e. markov brains). That is optimization should be based on score and having fewer gates.

### available functions
<DL>
  <dt>CONST[x]</dt>
  <dd>returns x. <i>x without CONST[] can be used in place of CONST[x]</i></dd>
  <dt>SUM[x,y,x,...]</dt>
  <dd>sums all elements in brackets</dd>
  <dt>MULT[x,y,x,...]</dt>
  <dd>multiples all elements in brackets</dd>
  <dt>SUBTRACT[x,y]</dt>
  <dd>subract y from x</dd>
  <dt>DIVIDE[x,y]</dt>
  <dd>divide x by y</dd>
  <dt>POW[x,y]</dt>
  <dd>x to the y power</dd>
  <dt>SIN[x]</dt>
  <dd>return sine of x</dd>
  <dt>COS[x]</dt>
  <dd>return cosine of x</dd>
  <dt>RANDOM[x,y]</dt>
  <dd>generate a random number between x and y</dd>
  <dt>UPDATE[]</dt>
  <dd>return the current value of GLOBAL::update</dd>
  <dt>DM_AVE["key_name"]</dt>
  <dd>if a (DataMap)[DataMap] is passed when MTree.evaluate is called then return the average of the values associated with "key_name"</dd>
  <dt>DM_SUM["key_name"]</dt>
  <dd>if a (DataMap)[DataMap] is passed when MTree.evaluate is called then return the sum of the values associated with "key_name"</dd>
  <dt>MANY[x,y,z,...]</dt>
  <dd>returns a vector with the values of {x,y,z,...}</dd>

### shorthand for MULT and SUM
MULT[x,y,z...] and SUM[x,y,z...] can be replaced by (x*y*z...) and (x+y+z...) respectively.<BR>
x,y,z etc can be other functions but within parathesis, there can only be one type of operator. MTree has no definition of order of operations, the user must resolve this with parathesis.






