Adding parameters in MABE is simple!<BR><BR>

<OL>
<LI> Add a static ParameterLink to your class to your .h file.
<LI> Add a call to Parameters::register_parameter to your .cpp file.
<LI> Use the parameter in your code.
</OL>

### Add a static ParameterLink to your class to your .h file.
Add a static shared_ptr to a ParameterLink of the correct type to the class that will use that parameter (the most).
<pre>
static shared_ptr&lt;ParameterLink&lt;int>> WorldSizePL;
</pre>
The "PL" at the end of this name indicates that this variable is a parameters link, and in particular that it is a parameters link to a value in the root table. This is a convention, and while it is not required, it is strongly suggested that you follow it so that your code is more readable.
###Add a call to Parameters::register_parameter to your .cpp file.
At the top of the associated .cpp file add the following.
<pre>
shared_ptr&lt;ParameterLink&lt;int>> YOUR_CLASS::WorldSizePL = Parameters::register_parameter("CATEGORY-WorldSize", 10, "size of the world");
</pre>
You will need to change YOUR_CLASS to the actual name of your class and CATEGORY to something meaningful like WORLD_BERRY or BRAIN_MARKOV.
<BR><BR><b>Category names</b><BR><BR>
What is this? In MABE all parameters names are made up of two parts, a category name and a um... name name. These two parts are separated by a "-". Within MABE the name of a parameter is always the whole name. The Category only comes up when dealing with settings files, where category is used to group parameters.
<BR><BR>
That's really it. MABE will now know about about your new parameter
<BR><BR>
You want to lookup the value in a parameter... or, right...
###Integrate parameter into code.
There are 3 common ways to integrate a parameter into code.
<OL>
<LI>localizing the value
<LI>using the parameters link
<LI>using a local parameters link (LPL)
</OL>
###localizing the value
When you localize the value, you make a local copy and then work with this local copy.<BR>The advantage of this method is that if you need to look up a variable a lot, this is the fastest solution and you can change this value with out needing to worry about it effecting anything else.<BR>The disadvantage is that this value is now disconnected from the parameters system. Updates to parameters will not effect this value.<BR><BR>
The process is simple, for example, this code exists in the BerryWorld constructor:
<pre>
foodTypes = (PT == nullptr) ? foodTypesPL->lookup() : PT->lookupInt("WORLD_BERRY-foodTypes");
</pre>
Here we are saying, that if this BerryWorld was not given a Parameters Table (PT) then we want to lookup the value for foodTypes directly from the root table (foodTypesPL is a link to the value in the root table), but if this BerryWorld has it's own PT then we want to look up the value in that PT.
###using the parameters link
If you wish, you can simply not localize the value, and use the parameters link whenever you wish to get that value. This has two effects. First, any time you lookup the value, you will get the current value from the table. Second, you will always get the value from the root table.
<BR><BR>for example:
<pre>
for (int i; i &lt; foodTypesPL->lookup(); i++){
</pre>
You can also use:
<pre>
foodTypesPL->set(value);
</pre>
This will change the value in the root table.
###using a local parameters link (LPL)
If you need your object to had access to both current values and name space, then LPL is for you!<BR><BR>
Consider the following from MultiGenome:
<pre>
<i>(from MultiGenome.h)</i>
shared_ptr&lt;ParameterLink&lt;int>> crossCountLPL;
</pre>
<pre>
<i>(from MultiGenome.cpp)</i>
crossCountLPL = (PT == nullptr) ? crossCountPL : Parameters::getIntLink("GENOME_MULTI-crossCount", PT);
</pre>
First, we add a member shared_ptr to a ParametersLink to the class. NOTE: this is not static. Each instance will have it's own copy!<BR>
Then, in the constructor for MultiGenome we assign crossCountLPL (Local Parameters Link) to either the root table PL, or link it to the entry in the local Parameters Table (PT).<BR><BR>
Now, we can use crossCountLPL in code with lookup() and set(value) functions. Using set(value) will change the value in what ever table the "LPL" is linked to.
