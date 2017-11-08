### Before we get started...
MABE is a command line program (at least for now) which means that you use it from the command line. If you are not familiar with working on the command line there are many tutorials on line (e.g. www.davidbaumgold.com/tutorials/command-line/). You should be able to navigate directories, and run programs before you go to the next step.

### Dependencies
If you have the dependencies below already, then continue to [Downloading and Running](), otherwise go to how to install and setup the dependencies for your computer: [Windows Guide](), [Mac OSX Guide](), or the [Linux Guide]()
* **Python3** (installation will be covered in the section of this guide for your computer)
In order to use some functions of MABE (the build tool and graphing), you will need to install python v3. Specifically you will need the following libraries: `matplotlib`, `pandas`, `numpy`, and `scipy`.
* **C++14 Compiler** (installation will be covered in the section of this guide for your computer)

## **Windows** Guide to Installing and Configuring the Dependencies

You will need a way to edit c++ code files, and a compiler to convert them into computer programs.
Choose one and follow that portion of the guide below. Once finished, continue to [Downloading and Running]():
* **Dev-C++ and the MinGW compiler** (*recommended*)
  - Typical installs require &lt;1.2 GB of hard disk space (99% of this is for the compiler tools)
* **Microsoft Visual Studio 2017** (compiler included)
  - Typical installs require 20-50 GB of hard disk space ([system requirements](https://www.visualstudio.com/en-us/productinfo/vs2017-system-requirements-vs))

### Dev-C++ and MinGW

**1. Download**
* [Dev-C++ IDE](http://www.bloodshed.net/dev/devcpp.html) (2.4 MB) Be sure to get the version _executable only_ *without* MinGW (because you'll install a necessary much more recent version using MSYS2)
* [MSYS2](http://www.msys2.org/) (70 MB) Get the one labeled *msys2-x86_64-...* unless you know you need the 32 bit version.

**2. Install Dev-C++**
* All defaults are okay. Just say 'Yes' or 'OK' to everything.

**3. Install MSYS2 (GCC 7.x)**
* All defaults are okay. Just say 'Yes' or 'OK' to everything but make sure to note the location of the install.
* Select 'Run MSYS2' on the final screen, or luanch it using the shortcut installed in Start.
* Run the following commands and press enter when asked a Y/n question. (Note the Capital 'S' in the commands).

```bash
pacman -Syu
```
* Now close the window (you may need to kill the application).
* Open msys2 again to type more commands.
```bash
pacman -Syu
pacman -S mingw-w64-x86_64-gcc gdb
```

**4. Set the home directory** to be the same as your usual one (optional, otherwise if you skip this then your home dir is in `/c/Users/YOURNAME` where your should replace `YOURNAME` with your username).
* Run `Command Prompt` as Administrator.
  - Open the Windows/Start Menu and type `cmd`.
  - Right-click on Command Prompt and select `Run as administrator`.
* type exactly or copy and paste `copy C:\msys64\home\%username%\* %UserProfile%` but change the msys64 path if yours is different.
* type exactly or copy and paste `rmdir /S C:\msys64\home\%username%` but change the msys64 path if yours is different.
* type exactly or copy and paste `mklink /J "C:\msys64\home\jory" %UserProfile%` but change the msys64 path if yours is different.
* Finish by typing `pacman -Fy`

**5. Configure Dev-C++** to work with the latest MinGW compiler
* Open Dev-C++ and set up any first-time preferences to your liking.
* If it doesn't ask you about a compiler, then open the window by clicking on:
  - Tools > Compiler Options...
* Click the right-most plus button, the tooltip for this button says "*add a compiler set by folder*"
* Locate the msys64 folder (where you installed it; usually `C:\msys64`), and select the mingw64 folder inside it, then click OK.
* Click the Directories tab.
* Click the lower-right browse-for-folder icon and navigate to and select msys64/usr/bin (usually `C:\msys64\usr\bin`).
* Click Add.
* Click the Programs tab.
* Change `mingw32-make.exe` to `make.exe`
* Click Okay.

**6. Verify Everything Works**
* In Dev-C++, go to `File` &gt; `New` &gt; `Project`
* Select the Tab named `Console`
* Pick `Hello World` and name the project something. Click Okay.
* Press F11 to initiate both a compile & run. (See Execute Menu for the associated menu item)
* You should see the program run and say `hello world` on the screen meaning your environment is setup correctly.

Continue to [Installing Python]()

### Microsoft Visual Studio 2017

**1. Download**
* Download the **Community Edition** from [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)

**2. Install**
* When asked about which Workloads to install (optional components), select **Desktop development with C++** and continue.

**3. Install MSYS2 (GCC 7.x)**
* All defaults are okay. Just say 'Yes' or 'OK' to everything but make sure to note the location of the install.
* Select 'Run MSYS2' on the final screen, or luanch it using the shortcut installed in Start.
* Run the following commands and press enter when asked a Y/n question. (Note the Capital 'S' in the commands).

```bash
pacman -Syu
```
* Now close the window (you may need to kill the application).
* Open msys2 again to type more commands.
```bash
pacman -Syu
```

**4. Set the home directory** to be the same as your usual one (optional, otherwise if you skip this then your home dir is in `/c/Users/YOURNAME` where your should replace `YOURNAME` with your username).
* Run `Command Prompt` as Administrator.
  - Open the Windows/Start Menu and type `cmd`.
  - Right-click on Command Prompt and select `Run as administrator`.
* type exactly or copy and paste `copy C:\msys64\home\%username%\* %UserProfile%` but change the msys64 path if yours is different.
* type exactly or copy and paste `rmdir /S C:\msys64\home\%username%` but change the msys64 path if yours is different.
* type exactly or copy and paste `mklink /J "C:\msys64\home\jory" %UserProfile%` but change the msys64 path if yours is different.
* Finish by typing `pacman -Fy`

Continue to [Installing Python]()

### Installing Python3 on Windows

**1. Download**
* Download [from here](https://conda.io/miniconda.html) the Python 3.x 64-bit installer, unless you know you need something else. 

**2. Install** by running the installer.
* All defaults are okay.
* When it asks if it should automatically add to the path, say `yes`.

**3. Add python to the MSYS2 path**
* open an MSYS2 terminal (Windows menu, type `msys2`)
* open the `.bashrc` file by typing: `notepad .bashrc`
* A

The only other difference you will need to be aware of is that on windows you will run MABE from the command line with "MABE.exe" as apposed to "./MABE".

## Mac OSX Guide to Installing and Configuring Dependencies

**(Coming Soon...)**

## Linux Guide to Installing and Configuring Dependencies

**(Coming Soon...)**

## Downloading and Running MABE
In order to use MABE, you must first download the code from github.
1. Go to the GitHub page for MABE: <a href="https://github.com/Hintzelab/MABE/">https://github.com/Hintzelab/MABE</a> 
2. Click on the button labeled "Clone or download" on the right side of the screen.
3. A drop down menu will appear-- click on "Download ZIP"<BR>
4. This automatically downloads a compressed version of all of the MABE code.
5. When the download is complete, open it.
6. You should see a window with one folder called "FIX ME". Click and drag this folder to your desktop (or where ever you would like to keep MABE on your computer.)


### Compiling Mabe
In order to run MABE, you must create an executable by compiling the code. You can choose to compile MABE on the command line or with a program.<BR>
[Click here to set up MABE from the command line](Setup-Command-Line)<BR>
[Click here to set up MABE with Xcode](Setup-Xcode)<BR>
[Click here to set up MABE with Visual Studio](Setup-Visual-Studio)<BR>
 
### Running MABE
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

### Output Files
List the contents of this directory you will see two new files (note on windows, ls = dir).
<pre> 
> ls
ave.csv  max.csv  MABE
</pre>
Open ave.csv in your editor of choice. You will see that the first line lists column names and the following lines list values.
<pre>
update,score,total,switches,food0,food1,food2,genomeLength,gates,DeterministicGates
0.000000,0.472000,0.476667,0.003333,148.616667,0.213333,0.263333,10000.000000,6.160000,6.160000
10.000000,1.800000,1.916667,0.083333,304.516667,1.513333,0.403333,10130.130000,5.730000,5.730000
20.000000,23.120667,75.106667,37.133333,87.196667,37.526667,37.580000,10160.200000,4.880000,4.880000
</pre>
Close ave.csv
### Generating Settings Files
If you run MABE with the '-s' command line option, MABE will generate settings files.
<pre>./MABE -s</pre>
If you look at the contents of your directory now, you will see some new settings files. Settings files end with ".cfg"<BR>
<pre>>ls<BR>
ave.csv  MABE  settings_organism.cfg
max.csv  settings.cfg  settings_world.cfg
</pre>
Open "settings_world.cfg" and you will see something like this:
<pre>
% GLOBAL
  mode = run                               # (string) mode to run MABE in [run,test]
  outputDirectory = ./                     # (string) where files will be written
  popSize = 100                            # (int) number of genomes in the populaiton
  randomSeed = 101                         # (int) seed for random number generator, if -1 random number generator will be seeded randomly
  updates = 20                             # (int) how long the program will run

% ARCHIVIST
  outputMethod = default                   # (string) output method, [default, LODwAP (Line of Decent with Aggressive Pruning), SSwD (SnapShot with Delay)]

% ARCHIVIST_DEFAULT
  aveFileColumns = []                      # (string) data to be saved into average file (must be values that can generate an average). If empty, MABE will try to figure it out
  aveFileName = pop.csv                    # (string) name of average file (saves population averages)
  maxFileName = max.csv                    # (string) name of max file (saves data on organism with max "score" as determined by Optimizer)
<etc...>
</pre>
The settings files contain all of the possible settings for MABE. Looking through these files is a great way to see what MABE can do.
### Loading Settings Files
If you want MABE to use the parameters settings from files, you must use the "-f" command line option.
<pre>
./MABE -f settings.cfg settings_organism.cfg settings_world.cfg
</pre>
or you could run:
<pre>
./MABE -f settings*
</pre>
If a parameter is defined in more than one file, the last instance of the variable will set the parameter. In this case, the order in which the files are listed would matter, and you would not be able to use "settings*".
### Command Line Settings
You can also set parameters on the command line using the "-p" command line option. For example, if you wanted to set the randomSeed to 102, popSize to 240 and the brainType to Wire, you could run the following:
<pre>./MABE -p GLOBAL-randomSeed 102 GLOBAL-popSize 250 BRAIN-brainType Wire</pre>
You can use the "-f" and "-p" options together, parameters set on the command line will overwrite parameters set in files. Additionally, you can use the "-s" option with both "-f" and "-p". The settings files generated will contain the state of parameters after all files and the command line details have been read.
### Generating More Data
Run the following:
<pre>
./MABE -p GLOBAL-updates 100
</pre>
### Generating Graphs
Now that we have some more data, we can visualize this in a graph.<BR>In order to make graphs you will need to have Python and matplotlib (a graphing package for Python) installed.
You can find guides online to help install both of these. It is advisable to install the latest version of Python (version 3.0 or later as opposed to 2). Once you have Python and matplotlib, try running: 
<pre>python PythonTools/MGraph.py</pre>
After a few seconds, you should see a couple of plots pop open showing your data.<BR>
[For more about graphing click here](MGraph)
### Go Forth! Do Science!
That's it, you are up and running. Do let us know what awesome things you do with MABE! Please contact us if you need any help or find any errors!