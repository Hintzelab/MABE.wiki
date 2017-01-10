###Before we get started...
MABE is a command line program (at least for now) which means that you use it from the command line. If you are not familiar with working on the command line there are many tutorials on line (e.g. www.davidbaumgold.com/tutorials/command-line/). You should be able to navigate directories, edit files, and run programs before you go to the next step.
<BR><BR>
In order to use some functions of MABE (the build tool and graphing) you will need to install python. We suggest python 3 or later. You can find python at [www.python.org](www.python.org). When you install python, you should also install the following libraries: matplotlib, pandas, numpy and, scipy.
###Running MABE on windows
Unfortunately the command line on windows computers works differently then mac, linux and unix. While there are comparable commands between windows and mac/linux/unix computers, they have different names. This page is written from the mac/linux/unix point of view. For the most part, the issues can be resolved by using a file browser for navigation and file copying and visual studio for compiling when working in windows. This approach is simple and intuitive, and we strongly recommend it.<BR><BR>
The only other difference you will need to be aware of is that on windows you will run MABE from the command line with "MABE.exe" as apposed to "./MABE".
###Download MABE
In order to use MABE, you must first download the code from github.
<OL>
<LI> Go to the github page for MABE: <a href="https://github.com/ahnt/MABE/">https://github.com/ahnt/MABE</a> 
<LI> click on the button labeled "Clone or download" on the right side of the screen.
<LI> a drop down menu will appear, click on "Download ZIP"<BR>
<i>this automatically downloads a compressed version of all of the MABE code.</i>
<LI> when the download is complete, open it.
<LI> you should see a window with one folder called "BasicMarkovBrainTemplate-master". Click and drag this folder to your desktop (or where ever you would like to keep MABE on your computer.)
</OL>
###Compiling MABE
In order to run MABE, you must create an executable by compiling the code. You can choose to compile MABE on the command line or with a program.<BR>
[click here to set up MABE from the command line.](Setup-Command-Line)<BR>
[click here to set up MABE with Xcode.](Setup-Xcode)<BR>
[click here to set up MABE with Visual Studio.](Setup-Visual-Studio)<BR>
 
###Running MABE
Navigate to the directory containing your MABE executable and enter the following on the command line:
<pre>./MABE</pre>
or, if you are on a windows computer:
<pre>MABE.exe</pre>
In either case you should see something like this:
<pre>


	MM   MM      A       BBBBBB    EEEEEE
	MMM MMM     AAA      BB   BB   EE
	MMMMMMM    AA AA     BBBBBB    EEEEEE
	MM M MM   AAAAAAA    BB   BB   EE
	MM   MM  AA     AA   BBBBBB    EEEEEE

	Modular    Agent      Based    Evolver


	http://hintzelab.msu.edu/MABE


	for help run MABE with the "-h" flag (i.e. ./MABE -h).

Using Random Seed: 101
BerryWorld requires brains with at least 7 nodes.
    4 Inputs	 nodes 0 to 3
    3 Outputs	 nodes 4 to 6
The default group is a population of 100 organisms with Circular<char> genomes and Markov brains.
Using GA Optimizer
Using Default Archivist

update: 0   maxFitness: 2.53333
update: 1   maxFitness: 2.66667
update: 2   maxFitness: 35.2
update: 3   maxFitness: 41.1333
update: 4   maxFitness: 38.9333
update: 5   maxFitness: 42
update: 6   maxFitness: 41.8
update: 7   maxFitness: 39.6
update: 8   maxFitness: 43.8667
update: 9   maxFitness: 46.5333
update: 10   maxFitness: 45.8
update: 11   maxFitness: 44.4
update: 12   maxFitness: 47.0667
update: 13   maxFitness: 44.4
update: 14   maxFitness: 45.8
update: 15   maxFitness: 47
update: 16   maxFitness: 43.8667
update: 17   maxFitness: 47.2667
update: 18   maxFitness: 47.4667
update: 19   maxFitness: 45.9333
update: 20   maxFitness: 47.4667
</pre>

###Output Files
List the contents of this directory you will see two new files (note on windows, ls = dir).
<pre> 
> ls
ave.csv  dominant.csv  MABE
</pre>
Open ave.csv in your editor of choice. You will see that the first line lists column names and the following lines list values.
<pre>
update,score,total,switches,food0,food1,food2,genomeLength,gates,DeterministicGates
0.000000,0.472000,0.476667,0.003333,148.616667,0.213333,0.263333,10000.000000,6.160000,6.160000
10.000000,1.800000,1.916667,0.083333,304.516667,1.513333,0.403333,10130.130000,5.730000,5.730000
20.000000,23.120667,75.106667,37.133333,87.196667,37.526667,37.580000,10160.200000,4.880000,4.880000
</pre>
Close ave.csv
###Generating Settings Files
If you run MABE with the '-s' command line option, MABE will generate settings files.
<pre>./MABE -s</pre>
If you look at the contents of your directory now, you will see some new settings files. Settings files end with ".cfg"<BR>
<pre>>ls<BR>
ave.csv       MABE          settings_organism.cfg
dominant.csv  settings.cfg  settings_world.cfg
</pre>
Open "settings_world.cfg" and you will see something like this:
<pre>
% GLOBAL
  groupNameSpaces = []                     # (string) name spaces (also names) of groups to be created (in addition to the defualt no name space group.)
  mode = run                               # (string) mode to run MABE in [run,test]
  outputDirectory = ./                     # (string) where files will be written
  popSize = 100                            # (int) number of genomes in the populaiton
  randomSeed = 101                         # (int) seed for random number generator, if -1 random number generator will be seeded randomly
  updates = 20                             # (int) how long the program will run

% ARCHIVIST
  outputMethod = default                   # (string) output method, [default, LODwAP (Line of Decent with Aggressive Pruning), SSwD (SnapShot with Delay)]

% ARCHIVIST_DEFAULT
  aveFileColumns = []                      # (string) data to be saved into average file (must be values that can generate an average). If empty, MABE will try to figure it out
  aveFileName = ave.csv                    # (string) name of average file (saves population averages)
  dominantFileName = dominant.csv          # (string) name of dominant file (saves data on dominant organism)
  dominantFileShowAllLists = 1             # (bool) lists named 'all'* in data map will be averaged and added to file. if true, raw 'all'* lists will also be added to the file
<etc...>
</pre>
The settings files contain all of the possible settings for MABE. Looking though these files is a great way to see what MABE can do.
###Loading Settings Files
If you want MABE to use the parameters settings from files, you must use the "-f" command line option.
<pre>
./MABE -f settings.cfg settings_organism.cfg settings_world.cfg
</pre>
or you could run:
<pre>
./MABE -f settings*
</pre>
If a parameter is defined in more than one file, the last instance of the variable will set the parameter. In this case, the order in which the files are listed would matter, and you would not be able to use "settnigs*".
###Command Line Settings
You can also set parameters on the command line using the "-p" command line option. For example, if you wanted to set the randomSeed to 102, popSize to 240 and the brainType to Wire, you could run the following:
<pre>./MABE -p GLOBAL-randomSeed 102 GLOBAL-popSize 250 BRAIN-brainType Wire</pre>
You can use the "-f" and "-p" options together, parameters set on the command line will overwrite parameters set in files. Additionally, you can use the "-s" option with both "-f" and "-p". The settings files generated will contain the state of parameters after all files and the command line have been read.
###Generating More Data
Run the following:
<pre>
./MABE -p GLOBAL-updates 100
</pre>
###Generating Graphs
Now that we have some more data, we can visualize this in a graph.<BR>In order to make graphs you will need to have python and matplotlib (a graphing package for python) installed.
You can find guides online to help install both of these. It is advisable to install the latest version of python (version 3.0 or later as apposed to 2). Once you have python and matplotlib, try running: 
<pre>../BasicMarkovBrainTemplate-master/PythonTools/mkGraphsFromDefaultRun.py</pre>
After a few seconds, you should see a couple of plots pop open showing you your data.<BR>
[For more about graphing click here](Python-Tools)
###Go Forth! Do Science!
That's it, you are up and running. Do let us know what awesome things you do with MABE! Please contact us if you need any help or find any errors!