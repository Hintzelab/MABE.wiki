Adding parameters in MABE is simple!<BR><BR>

<OL>
<LI> Add a static ParameterLink to your class to your .h file.
<LI> Add a call to Parameters::register_parameter to your .cpp file.
<LI> Use the parameter in your code.
</OL>

### Add a static ParameterLink to your class a .h file.
A static variable is a variable that exists outside of an instantiated object. When working with Parameters we used static variables because once we register a parameter we want it to persist and we want to be able to access it from anywhere in MABE.
<BR><BR>
The registerParameter() function (described below) returns a shared pointer to a ParametersLink (PL - a handle that lets us quickly access parameters). A static shared_ptr to a ParametersLink must be declared in a .h file (generally in the class where it will be used) to receive the PL created by a call to registerParameter(). The type of the ParameterLink must match the type of the parameter it links to. The declaration of a PL for an integer parameter called searchTime would look like:
<pre>
static shared_ptr&lt;ParameterLink&lt;int>> searchTimePL;
</pre>
The "PL" at the end of the variable name indicates that this variable is a parameter link. This is a convention, and while it is not required, it is strongly suggested that you follow it so that your code is more readable.
### Add a call to Parameters::register_parameter to a .cpp file.
At the top of the associated .cpp file add the following.
<pre>
shared_ptr&lt;ParameterLink&lt;TYPE>> [CLASS]::[PARAMETER_NAME]PL = Parameters::register_parameter("[CATEGORY]-[PARAMETER_NAME]", [DEFAULT_VALUE], "USAGE_MESSAGE");
</pre>

for example, if you were wanted to add the integer parameter searchTime to SearchWorld:

<pre>
shared_ptr&lt;ParameterLink&lt;int>> SearchWorld::searchTimePL = Parameters::register_parameter("WORLD_SEARCH-searchTime ", 30, "time organism has to locate target object");
</pre>

<BR><BR><b>Category names</b><BR><BR>
In MABE all parameters names are made up of two parts, a category name, and a 'parameter name'. These two parts are separated by a "-". Within MABE the name of a parameter is actually the full name (category name + '-' +'parameter name'). The dash in the name is used when creating configuration files, where the category name is used to group parameters.
<BR><BR>
In addition to creating the parameter, the registerParameter() function also sets the parameters default value, the type (as derived from the default value) and a usage message to appear in config files.

<b>String Parameters</b> must have their default value preceded by '(string)' in order to be recognized as type string.
<pre>
shared_ptr&lt;ParameterLink&lt;string>> SearchWorld::mapNamePL = Parameters::register_parameter("WORLD_SEARCH-mapName ", (string)"Arrakis", "name of map used to evaluate organism");
</pre>


### Working with Parameters in code
ParametersLinks (PLs) provide the interface to set parameter values and get parameter values.<BR><BR>
At this point, you should be familiar with Mabe Parameter name spaces (if not check out: [Parameters-Name-Space](Parameters-Name-Space)).
<BR><BR>
When a parameter is registered a PL for that Parameter is created. You can have different values for that parameter associated with different name spaces. In essence, there is a lookup table where different name space keys will return various values (while adhering to [name space inheritance](Parameters-Name-Space#name-space-inheritance))
<BR><BR>
When you want to get a value from a PL you use:
<pre>
auto val = searchTimePL->get(PT);

or

if (time > searchTimePL->get(PT)){ ...
</pre>
When you want to set a value in a PL you use:
<pre>
searchTimePL->set([VALUE],PT);
</pre>
note that VALUE must match the type of the PL.

<b> PT? </b><BR>You should right now be wondering what PT is. PT stands for ParametersTable. Each name space (a string) has an associated Parameters Table. You can get the PT for a given name space with:
<pre>
auto PT = Parameters::root->getTable([NAME_SPACE])
</pre>
If the PT for the indicated NAME_SPACE already exists, the function will return a shared pointer to the PT. If not, MABE will create the name space and associated PT and return a shared pointer to the new PT.

### Localizing Parameters
A lookup of a value from a PL is relatively fast, but many lookups can slow down execution. In some cases, it is a good idea to localize parameters - that is assign their value to a local variable. Some parameters can be localized in a constructor, others should be localized later.
<BR><BR>
<UL>
<LI>example 1: <BR> in test world, the user sets the number of outputs expected. This value sets the brain outputs and therefore can not change. This value can be localized in the constructor using a class member variable in TestWorld.
<LI>example 2: <BR> a world parameter "attackCost" that might change from one generation to the next can not be localized in the world constructor, but this parameter could be localized in a world evaluate function so that it only needs to be looked up once per generation.  
<LI>example 3: <BR> in CGP brains, the values generated by each operator are capped between a user defined min and max. It is not uncommon for a CGP brain to perform hundreds of calculations per brain update. In CGP brains, these values are localized on each brain update. Now rather than needing to look up the value for each operation, we only look it up once per update, which results in a reasonable execution time.
<pre>
	auto magnitudeMax = magnitudeMaxPL->get(PT);
	auto magnitudeMin = magnitudeMinPL->get(PT);
</pre>
</UL>