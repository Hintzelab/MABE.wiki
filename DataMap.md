A DataMap is used to collect arbitrary data about some object. The data is stored in a map, that is an unordered list of key value pairs. Data can be added to and removed from the DataMap.
DataMaps also include functions to save their contents to files.

###Usage
The Set() and Get() methods write values into and read values from a data Map. Append can be used to add lists of data one element at a time. See interface below for more instructions.

###Interface

void setOutputBehavior(const string& key, int _outputBehavior) {
void Merge(DataMap otherDataMap, bool replace = 0) {
Get*Vector(const string &key)
GetStringOfVector(const string &key) // retrieve a string from a dataMap with "key" - if not already string,  
                                        will be converted
double GetAverage(string key)
// take two strings (header and data), and a list of keys, and whether or not to save "{LIST}"s. convert data 
                                        from data map to header and data strings

inline void constructHeaderAndDataStrings(string& headerStr, string& dataStr, const vector<string>& keys, bool aveOnly = false) {


<DL>
<DT><pre>template<typename Type> void Set(const string &key, const Type& value)</pre> 
<DD>sets a key/value pair in DataMap

<DT><pre>string Get(const string &key);</pre>
<DD>retrieve the value associated with "key"

<DT><pre>template<typename Type> void Append(const string &key, const Type &value)</pre>
<DD>appends a value at "key" to a DataMap.<BR>
This creates a list with the format "[Value1,Value2,Value3,...]" associated with key.
If Set() is used on a list, it will overwrite the list.
If Append() is used with value what was assigned with Set(), an error will be reported and MABE will terminate.


vector<string> getColumnNames(){


<DT><pre>void Clear(const string &key)</pre>
<DD>Clear the key and it's data from the DataMap

<DT><pre>void ClearMap()</pre>
<DD>clear all keys (and data) from the DataMap

<DT><pre>bool fieldExists(const string &key);</pre>
<DD>retrun true DataMap contains key

<DT><pre>void writeToFile(const string &fileName, const vector<string>& keys = { }) </pre>
<DD>write the contents of this DataMap to fileName<BR>
This file will contain a header line with the key names. If keys is provided, then only write the values associated with keys.

<DT><pre>vector<string> getKeys()</pre>
<DD>return a vector with all of the keys in this DataMap
