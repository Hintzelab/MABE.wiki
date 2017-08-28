### Parameters and Name Space
MABEs parameters support name space. Name space provides a way to have different versions of the same parameter. Various parts of MABE make use of name space and the documentation for those parts will define how they use name space. In addition to allowing for different versions of a parameter, name spaces provide an inheritance methodology (see Name Space Inheritance below).
<BR><BR>
For the moment, lets consider this example... We are using MABE to study a predator/prey relationship. We have a world which takes two groups. A group of wolves and a group of sheep. Now lets assume that we want the population size of the wolf group to be 10 and the population size of the sheep group to be 100. We can use name space.
<BR>
In a config file where ever we want to set a value in the sheep name space we would open the name space and set the parameters and then close the name space.
<pre>
%GLOBAL
  popSize = 150
  + sheep::
    popSize = 100
  - (sheep::)
  + wolf::
    popSize = 10
  - (wolf::)
</pre>
Alternatively we could create the following config file
<pre>
%
GLOBAL-popSize = 150
+ sheep::
  GLOBAL-popSize = 100
- (sheep::)
+ wolf::
  GLOBAL-popSize = 10
- (wolf::)
</pre>
Lastly, you could create a settings file like this:
<pre>
%
GLOBAL-popSize = 150
sheep::GLOBAL-popSize = 100
wolf::GLOBAL-popSize = 10
</pre>
All three of these files would define the same parameters:<BR>
GLOBAL-popSize = 150<BR>
sheep::GLOBAL-popSize = 100<BR>
wolf::GLOBAL-popSize = 10<BR>
### Name Space on the command line
Name space works with the "-p" option:
<pre>
./MABE -p GLOBAL-popSize 150 sheep::GLOBAL-popSize 100 wolf::GLOBAL-popSize 10
</pre>

## Name Space Inheritance
If a parameter is requested with a name space and it can not be found, MABE will start a search for that parameter. The search will be conducted based on name space. Name spaces end in '::', but they can also contain '::' internally. If a parameter was searched for in the name space sheep::big:: and it was not found, MABE would search next in sheep:: and lastly in root::
<BR><BR>
root:: indicates the top level, and since everything is a child of "root::" we leave it off. When you see "root::" (in a config file for example) it denotes that MABE should use the top level version of the parameter.

## Inheritance Example

if these parameters were set:<BR>
&nbsp;&nbsp;&nbsp;&nbsp;GLOBAL-popSize = 45<BR>
&nbsp;&nbsp;&nbsp;&nbsp;sheep::GLOBAL-popSize = 20<BR>
&nbsp;&nbsp;&nbsp;&nbsp;sheep::big::GLOBAL-popSize = 10<BR>
<BR>
then:<BR>
&nbsp;&nbsp;&nbsp;&nbsp;sheep::big::GLOBAL-popSize would be 10<BR>
&nbsp;&nbsp;&nbsp;&nbsp;sheep::small::GLOBAL-popSize would be 20 (inherited from sheep::)<BR>
&nbsp;&nbsp;&nbsp;&nbsp;wolf::bitey::small::GLOBAL-popSize would be 45 (inherited from root::)<BR>

