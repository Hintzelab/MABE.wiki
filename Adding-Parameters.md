Adding parameters in MABE is simple!<BR><BR>

<OL>
<LI> Add a static ParameterLink to your class to your .h file.
<LI> Add a call to Parameters::register_parameter to your .cpp file.
<LI> Use the parameter in your code.
</OL>

### Add a static ParameterLink to your class to your .h file.
A static variable is a variable that exists outside of an instantiated object. When working with Parameters we used static variables because once we register a parameter we want it to persist and we want to be able to access it from anywhere in MABE.
<BR><BR>
The registerParameter() function (described below) returns a shared pointer to a ParametersLink (PL - a handle that lets us quickly access parameters). A static shared_ptr to a ParametersLink must be declared in a .h file (generally in the class where it will be used). The type of the ParameterLink must match the type of the parameter it links to. The declaration of a PL for an integer parameter called searchTime would look like:
<pre>
static shared_ptr&lt;ParameterLink&lt;int>> searchTimePL;
</pre>
The "PL" at the end of the variable name indicates that this variable is a parameter link. This is a convention, and while it is not required, it is strongly suggested that you follow it so that your code is more readable.
### Add a call to Parameters::register_parameter to your .cpp file.
At the top of the associated .cpp file add the following.
<pre>
shared_ptr&lt;ParameterLink&lt;TYPE>> [CLASS]::[PARAMETER_NAME]PL = Parameters::register_parameter("[CATEGORY]-[PARAMETER_NAME]", [DEFAULT_VALUE], "USAGE_MESSAGE");
</pre>

for example, if you were wanted to add the integer parameter searchTime to SearchWorld:

<pre>
shared_ptr&lt;ParameterLink&lt;int>> SearchWorld::searchTimePL = Parameters::register_parameter("WORLD_SEARCH-searchTime ", 30, "time organism has to locate target object");
</pre>

<BR><BR><b>Category names</b><BR><BR>
In MABE all parameters names are made up of two parts, a category name, and a 'parameter name'. These two parts are separated by a "-". Within MABE the name of a parameter is actually the full name (category name + 'parameter name'). The dash in the name is used when creating configuration files, where the category name is used to group parameters.
<BR><BR>
In addition to creating the parameter, the registerParameter function also sets the parameters default value, the type (as derived from the default value) and a usage message to appear in config files.

<b>String Parameters</b> must have their default values preceded by (string) in order to be recognized as type string.
<pre>
shared_ptr&lt;ParameterLink&lt;string>> SearchWorld::mapNamePL = Parameters::register_parameter("WORLD_SEARCH-mapName ", (string)"Arrakis", "name of map used to evaluate organism");
</pre>


### Working with Parameters in code
ParametersLinks (PLs) provide the interface to set parameter values and get parameter values.<BR><BR>
At this point, you should be familiar with Mabe Parameter name spaces (if not check out: [Parameters-Name-Space](Parameters-Name-Space)).
<BR><BR>
When a parameter is registered a PL for that Parameter is created. You can have different values for that parameter associated with different name spaces. In essance, there is a lookup table where 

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
