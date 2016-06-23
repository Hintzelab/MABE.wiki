MABE includes a collection of python programs to help analyse data. These programs are kept in the PythonTools directory.<BR>
<BR>
In order to make graphs you will need to have python and matplotlib (a graphing package for python) installed. You can find guides online to help install both of these. It is advisable to install the latest version of python (version 3.0 or later as apposed to 2).


###mkGraphsFromDefaultRun.py
mkGraphsFromDefaultRun.py is a graphing program that makes graphs from default runs...<BR>
While this program will not generate all of the possible graphs that you might need, it provides a way for you to visualize your data without spending a lot of time.
If you run mkGraphsFromDefaultRun.py in a directory where you have run MABE, graphs will automatically be generated from the ave.csv and dominant.csv files. These graphs show graphs for every column in ave.csv, in addition, the same columns from dominant.csv are also graphed.
<pre>mkGraphsFromDefaultRun.py</pre>
After a we seconds, you should see images like these...
[[images/PYTHON/MABE_Graph_Ave.png]]

[[images/PYTHON/MABE_Graph_Dom.png]]
To quit, either close these images, or press \<ctrl-c\> on the command line and then scroll over one of the images.
###mkGraphsFromDefaultRun.py Custom Graphs
mkGraphsFromDefaultRun.py can also render custom graphs.
For example to create a graph with food1, food2, score and switches graphed against updates:
<pre>PythonTools/mkGraphsFromDefaultRun.py -c "ave,update,food1,food2,score,switches"</pre>
[[images/PYTHON/MABE_CustomGraph.png]]
###mkGraphsFromDefaultRun.py -h option
run mkGraphsFromDefaultRun.py with the "-h" option to see all of the options
<pre>PythonTools/mkGraphsFromDefaultRun.py -h

PythonTools/mkGraphsFromDefaultRun.py [-h][-t title][-s pdf|png][-l][-c "source,x-axis,[alpha X,][legend location,][style,][line width X,]data1,data2,..."]

  -h show this help message
  -s do not display graph(s), save image(s) instead ("pdf" or "png" format)
  -l also load and graph Line of Decent (data.csv)
  -t add a prefix to a title
  -n number of columns in table (non-custom)
  -c make a custom graph - arguments must be in order, optional arguments can be left out
       source = ave | dom | LOD (for LOD, must also use -l flag)
       x-axis = which column to use for x-axis
       alpha = optional - transparency of ploted data (default "alpha .5")
             alpha [ 0 .. 1 ] 
       legend location = optional (default "lower right")
             upper left | upper right | lower left | lower right | center left | center right | upper center | lower center | center
       style = optional - style of plot (default "-dif")
             - | . | o | * | x | -- | -. | -o | -* | -x | .dif | -dif
             .dif = point plot with diffrent markers, -dif = line plot with diffrent markers
       line width = optional (default "line width 1")
             [1 .. ]
       data* = columns to graph
</pre>