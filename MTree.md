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

### using an MTree in code
You can construct an MTree from a string with:
<pre>
myMT= stringToMTree("DM_AVE[score]*(10-DM_AVE[gates])");
</pre> 

When you want to evaluate an MTree, you call the eval function on the MTree.

<pre>
double opVal = myMT->eval(dataMap, PT, vect)[0];
</pre>
where dataMap is some DataMap, PT is a parameters table, and vect is a vector\<vector\<double\>\>.

You can leave out any of the parameters if they are not needed (see below for how dataMap, PT, and vect are used in an MTree.)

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
  <dt>VECT[x,y]</dt>
  <dd>if a Vector<Vector<double>> is passed when MTree.evaluate is called, then return the value in vect[x][y] (this can be used to provide access to values that are only known at runtime.)</dd>
  <dt>IF[x,y,z]</dt>
  <dd>if x > 0 then y else z</dd>
  <dt>MIN[x,y]</dt>
  <dd>lesser of x and y</dd>
  <dt>MAX[x,y]</dt>
  <dd>greaterof x and y</dd>
  <dt>REMAP[x,y,z,a,b]</dt>
  <dd>if one argument, return x clamped [0,1] </dd>
  <dd>if three arguments, return x clamped [y,z] and scaled to [0,1] </dd>
  <dd>if five arguments, return x clamped [y,z] and scaled to [a,b] </dd>
  <dt>SIGMOID[x,y,z,a]</dt>
  <dd>returns value in range [0,1]</dd>
  <dd>with 2 arguments, x is value to remap, y is strength of sigmoid function</dd>
  <dd>with 4 arguments, x will be bounded and scaled to [0,1] by [z,a] before sigmod function is applied.</dd>
  <dt>MOD[x,y]</dt>
  <dd>x % y</dd>
  <dt>ABS[x]</dt>
  <dd>absolute value of x</dd>


### shorthand for MULT and SUM
MULT[x,y,z...] and SUM[x,y,z...] can be replaced by (x*y*z...) and (x+y+z...) respectively.<BR>
x,y,z, etc. can be other functions but within parathesis, there can only be one type of operator. MTree has no definition of order of operations, the user must resolve this with parathesis.

### shorthand for SUB, DIVIDE, and POW
SUB[x,y], DIVIDE[x,y] and POW[x,y] can be replaced by
(x-y), (x/y) and, (x^y) respectively as in MULT and SUM, with the exception that only two terms are allowed.






