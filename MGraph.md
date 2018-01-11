# this page is out of data - the command is pythonTools/mgraph.py (most everything else is correct)


MABE comes with a Python tool called MGraph.py which can generate graphs from MABE data.

### Requirements
In order to make graphs you will need to have Python and matplotlib (a graphing package for python) installed. You can find guides online to help install both of these. It is advisable to install the latest version of python (version 3.0 or later as opposed to 2).

### MGraph.py
MGraph.py is a graphing program that makes graphs from csv files...<BR>
While this program will not generate all of the possible graphs that you might need, it provides a way for you to visualize your data with minimal effort.
<BR><BR>
to run MGraph.py enter:
<pre>
python [path to your MABE code]/PythonTools/MGraph.py
</pre>
If you run MGraph.py in a directory where you have run MABE, graphs will automatically be generated from the pop.csv and max.csv files. These graphs are generated for every column in pop.csv, in addition, the same columns from max.csv are also graphed.
After a few seconds, you should see images like these...
[[images/PYTHON/MABE_Graph_Ave.png]]

[[images/PYTHON/MABE_Graph_Dom.png]]
To quit, either close these images or press \<ctrl-c\> on the command line and then scroll over one of the images.
### mkGraphsFromDefaultRun.py Custom Graphs
MGraph.py can also render custom graphs.
For example to create a graph with food1, food2, score and switches graphed against updates:
<pre>python PythonTools/MGraph.py -files ave -data food1_AVE food2_AVE score_AVE switches_AVE -combineData -pltStyle randomLine"</pre>
[[images/PYTHON/MABE_CustomGraph.png]]
### MGraph.py -h option
We continue to add features to MGraph.py. To see all of the options run MGraph.py with the "-h" option.
<pre>python PythonTools/MGraph.py -h
</pre>