Time series are lists of lists of numbers. Each outer list represents a set of data recorded over time (samples) and each inner list represents individual pieces of data recorded at each time. Here we are primarily interested in time series that relate to brain states (inputs, outputs, and hidden/internal states) and world states.<BR>
<BR>
### data structure
In MABE, time series are just vector<vector<double>>. We also define the idea of an integer time series (intTimeSeries), defined as a vector<vector<int>> used to store discreet value time series. The TS:timeSeries and TS:intTimeSeries types are defined with type defs:
```bash
typedef std::vector<std::vector<double>> TimeSeries;
typedef std::vector<std::vector<int>> intTimeSeries;
```
### continuous value vs. discreet value time series
Generally speaking, we will collect data either into a timeSeries(continuous value) or intTimeSeries(discreet value). But all of the information theory functions (and the other functions described below) only operate on intTimeSeries. The continuous value definition was provided so that data could be collected without having to make decisions about how to discretize that data. To convert continuous value time series to discreet value time series you need to use a discretization function like TS::remapToIntTimeSeries(). Discretization functions take a timeSeries and convert it to an intTimeSeries using some rule. That rule may be simple (e.g. for every value in the time series, [if <= 0, set to 0] and [if > 0 set to 1]) or more complex (for each entry in each sample, find the median across all samples and then threshold values in that entry position in all samples to 0 or 1 based on this median value).
### creating and adding to timeSeries or intTimeSeries
Good news, these are just vectors or vectors, so all the normal vector operations are valid!
### to string and visualization tools
```bash
// convert one sample from an intTimeSeries to a string, sep will be placed between elements
std::string TimeSeriesSampleToString(const std::vector<int>& sample, const std::string& sep = " ");
	
// convert an intTimeSeries to a vector<string>, sep will be placed between elements
std::vector<std::string> TimeSeriesToVectString(const intTimeSeries& X, const std::string& sep = " ");

// convert an intTimeSeries to a string, sepSample will be placed between samples, and sepElement between elements in each sample
std::string TimeSeriesToString(const intTimeSeries& X, const std::string& sepElement = " ", const std::string& sepSample = "\n");
```
### intTimeSeries manipulation tools
```bash
enum class Position { FIRST, LAST }; // used with trimTimeSeries and extendTimeSeries

// given a intTimeSeries and a list of indices, return a new intTimeSeries where each state 
// only has elements indicated by indices
// example indices: {0,1,3}
// old intTimeSeries    new intTimeSeries
// 4,5,3,2,1    ->    4,5,2
// 3,1,2,1,1    ->    3,1,1
// 9,9,1,2,3    ->    9,9,2
intTimeSeries subSetTimeSeries(const intTimeSeries& X, const std::vector<int>& indices);

// given a intTimeSeries (i.e. vector<vector<int>>) X return a vector<intTimeSeries>
// were each element of states of X is now it's own intTimeSeries
// (used to isolate features, for example, when calculating fragmentation)
std::vector<intTimeSeries> deconstructTimeSeries(const intTimeSeries& X);
```



 