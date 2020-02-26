### Before we get started...
MABE is a command line program (at least for now) which means that you use it from the command line. If you are not familiar with working on the command line there are many tutorials online (e.g. www.davidbaumgold.com/tutorials/command-line/). You should be able to navigate directories, and run programs before you go to the next step.

### Dependencies
Mabe requires a set of software to be installed. The following sections detail which software to install and how to configure them. Pick and follow the appropriate guide for your system below: 
* [Windows Guide](#windows-guide-to-installing-and-configuring-the-dependencies)
* [Mac OSX Guide](#mac-osx-guide-to-installing-and-configuring-dependencies)
* [Linux Guide](#linux-guide-to-installing-and-configuring-dependencies)

_For experienced users, the following is the required software._
* _A linux-like **terminal**._
* _**Python >= 3.5** (installation will be covered in the section of this guide for your computer)_
_In order to use some functions of MABE (the build tool and graphing), you will need to install python v3.5 or greater. Specifically you will need the following libraries if you are providing your own python: `matplotlib`, `pandas`, `numpy`, and `scipy`._
* _**C++14 Compiler**_

_If you already have the required software you can skip ahead to [Downloading and Running MABE](#downloading-and-running-mabe)_

## **Windows** Guide to Installing and Configuring the Dependencies

You will need a way to edit c++ code files, and a compiler to convert them into computer programs.
There are three ways to achieve this; pick whichever one suits your needs:
* **Microsoft Visual Studio 2017 with Terminal** (*easier to set up, but a much longer download*) [Jump to guide](#installing-microsoft-visual-studio-2017--terminal-on-windows)
  - Typical installs require 20-50 GB of hard disk space ([system requirements](https://www.visualstudio.com/en-us/productinfo/vs2017-system-requirements-vs))
* **Dev-C++ and the MinGW compiler with Terminal** (*a much smaller download, but a few more setup steps*) [Jump to guide](#installing-dev-c-mingw-and-terminal-on-windows)
  - Typical installs require &lt;1.2 GB of hard disk space (99% of this is for the compiler tools)
* **Just MinGW with Terminal** &lt;1.2 GB of hard disk space. Use this if you are very comfortable with the linux command line interface. You will need to use Notepad++, vim, or another editor to edit files. [Jump to guide](#installing-only-mingw-and-terminal-on-windows)

### Installing Microsoft Visual Studio 2017 & Terminal on Windows

**1. Install Visual Studio 2017**
* Download the **Community Edition** from [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)
* Run the installer and...
* When asked about which Workloads to install (optional components), select **Desktop development with C++** and continue to the next step.

**2. Install MSYS2 (GCC 7.x)**
* Download the MSYS2 installer from [http://www.msys2.org/](http://www.msys2.org/) (70 MB) Get the one labeled *msys2-x86_64-...* unless you know you need the 32-bit version, in which case edit the following commands as necessary [rare].
* Run the installer and...
* All defaults are okay. Just say 'Yes' or 'OK' to everything but make sure to note the location of the install.
* Select 'Run MSYS2' on the final screen, or launch it using the shortcut installed in Start.
* Run the following commands (copy and paste them).

```bash
pacman -Syu --noconfirm
```
* Now close the window (you may need to kill the application).
* Open msys2 again to type more commands.
```bash
pacman -Syu --noconfirm
pacman -S --needed --noconfirm git \
man nano vim emacs
```
* Close the window.
* **Important** Anytime you want to run the command line you have installed, run it using the `MSYS2 MinGW 64-bit` shortcut in the Start Menu.
* Continue to the next step.

**3. Set the default home directory** to be the same as your usual one. This is optional but highly recommended. If you skip this then you can only access your Windows home directory by typing `cd /c/Users/YOURNAME` (where your should replace `YOURNAME` with your username). After making this change, you can access your home directory by typing `cd ~` and it will be the default directory when you open the terminal.
* Go to the Start menu, and click Run. Or Press `WinKey+R` where WinKey is the Windows Key.
* Type `SystemPropertiesAdvanced` and click OK
* Click the Environment Variables button near the bottom.
* Click the New... button in the upper half of the window.
* Type `HOME` and `%USERPROFILE%` for Variable Name and Variable Value respectively.
* Click OK on all the windows to close them.

Continue to [Installing Python on Windows](#installing-python3-on-windows)

### Installing Dev-C++, MinGW, and Terminal on Windows

**1. Install Dev-C++**
* Download the Dev-C++ IDE (the one WITHOUT compiler!) from [http://orwelldevcpp.blogspot.com](http://sourceforge.net/projects/orwelldevcpp/files/Setup%20Releases/Dev-Cpp%205.11%20No%20Compiler%20Setup.exe/download) (2 MB) Be sure to get the version _executable only_ *without* MinGW (because you'll install a necessary much more recent version using MSYS2)
* Run the installer and...
* All defaults are okay. Just say 'Yes' or 'OK' to everything.
* Continue to the next step.

**2. Install MSYS2 (GCC 7.x)**
* Download the MSYS2 installer from [http://www.msys2.org/](http://www.msys2.org/) (70 MB) Get the one labeled *msys2-x86_64-...* unless you know you need the 32-bit version, in which case edit the following commands as necessary [rare].
* Run the installer and...
* All defaults are okay. Just say 'Yes' or 'OK' to everything but make sure to note the location of the install.
* Select 'Run MSYS2' on the final screen, or launch it using the shortcut installed in Start.
* Run the following commands (copy and paste them).

```bash
pacman -Syu --noconfirm
```
* Now close the window (you may need to kill the application).
* Open msys2 again to type more commands.
```bash
pacman -Syu --noconfirm
pacman -S --needed --noconfirm git \
base-devel mingw-w64-x86_64-toolchain \
winpty gdb man nano vim emacs
```
* Close the window.
* **Important** Anytime you want to run the terminal you have installed, run it using the `MSYS2 MinGW 64-bit` shortcut in the Start Menu, not `MSYS2` where GCC will not work.
* Continue to the next step.

**3. Set the home directory** to be the same as your usual one. This is optional but highly recommended. If you skip this then your home dir is in `/c/Users/YOURNAME` where you should replace `YOURNAME` with your username).
* Go to the Start menu, and click Run. Or Press `WinKey+R` where WinKey is the Windows Key.
* Type `SystemPropertiesAdvanced` and click OK
* Click the Environment Variables button near the bottom.
* Click the New... button in the upper half of the window.
* Type `HOME` and `%USERPROFILE%` for Variable Name and Variable Value respectively.
* Click OK on all the windows to close them.
* Continue to the next step.

**4. Configure Dev-C++** to work with the latest MinGW compiler
* Open Dev-C++ and set up any first-time preferences to your liking.
* If it doesn't ask you about a compiler, then open the window by clicking on:
  - Tools > Compiler Options...
* Click the right-most plus button, the tooltip for this button says "*add a compiler set by folder*"
* Locate the msys64 folder (where you installed it; usually `C:\msys64`), and select the mingw64 folder inside it, then click OK.
* Click the Programs tab.
* Change `mingw32-make.exe` to be the full path which by default is `C:\msys64\usr\bin\make.exe` unless you changed it during install.
* Click Okay.
* Continue to the next step.
* **NOTE:** if you're having problems with steps 5 or opening the generated MABE project file, then try step 4 again, but first reset the settings by deleting ALL configurations as you may have created multiples that are conflicting with each other:
  - Tools > Compiler Options... Then click the trash can icon (and confirming) until there are no more entries to delete.

**5. Verify Everything Works**
* In Dev-C++, go to `File` &gt; `New` &gt; `Project`
* Select the Tab named `Console`
* Pick `Hello World` and name the project something. Click Okay.
* Press F11 to initiate both a compile & run. (See Execute Menu for the associated menu item)
* You should see the program run and say `hello world` on the screen meaning your environment is setup correctly.

Continue to [Installing Python3 on Windows](#installing-python3-on-windows)

### Installing only MinGW and Terminal on Windows

**1. Install MSYS2 (GCC 7.x)**
* Download the MSYS2 installer from [http://www.msys2.org/](http://www.msys2.org/) (70 MB) Get the one labeled *msys2-x86_64-...* unless you know you need the 32-bit version, in which case edit the following commands as necessary [rare].
* Run the installer and...
* All defaults are okay. Just say 'Yes' or 'OK' to everything but make sure to note the location of the install.
* Select 'Run MSYS2' on the final screen, or launch it using the shortcut installed in Start.
* Run the following commands (copy and paste them).

```bash
pacman -Syu --noconfirm
```
* Now close the window (you may need to kill the application).
* Open msys2 again to type more commands.
```bash
pacman -Syu --noconfirm
pacman -S --needed --noconfirm git \
base-devel mingw-w64-x86_64-toolchain \
winpty gdb man nano vim emacs
```
* Close the window.
* **Important** Anytime you want to run the terminal you have installed, run it using the `MSYS2 MinGW 64-bit` shortcut in the Start Menu, not `MSYS2` where GCC will not work.
* Continue to the next step.

**2. Set the home directory** to be the same as your usual one. This is optional but highly recommended. If you skip this then your home dir is in `/c/Users/YOURNAME` where you should replace `YOURNAME` with your username).
* Go to the Start menu, and click Run. Or Press `WinKey+R` where WinKey is the Windows Key.
* Type `SystemPropertiesAdvanced` and click OK
* Click the Environment Variables button near the bottom.
* Click the New... button in the upper half of the window.
* Type `HOME` and `%USERPROFILE%` for Variable Name and Variable Value respectively.
* Click OK on all the windows to close them.

**3. Using** Make sure each time you want to use the terminal to open the shortcut in your start menu called *MSYS2 MinGW 64-bit*

Continue to [Installing Python3 on Windows](#installing-python3-on-windows)

### Installing Python3 on Windows

**1. Install Notepad++**.
* Download the Notepad++ text editor from [https://notepad-plus-plus.org/download](https://notepad-plus-plus.org/download), the one called *Notepad++ Installer 64-bit x64*.
* Run the installer and...
* All defaults are okay. You can disable context menu integration if you don't want it to show on right-clicked files.
* Continue to the next step.

**2. Install Python3**.
* Download the Miniconda Python3 installer from [https://conda.io/miniconda.html](https://conda.io/miniconda.html) the one called Python 3.x 64-bit, unless you know you need something else. 
* Run the installer and...
* All defaults are okay.
* When it asks if it should automatically add to the path, say **`No`**.
* Continue to the next step.

**3. Make the terminal aware of python**
* open the terminal (Windows menu, type `mingw` in search; it's the 64-bit one)
* open the `.bash_profile` file by typing: `start notepad++ .bash_profile`
* Add the following line (copy paste) anywhere in the file, save, and close.
  * `export PATH=/c/Users/[YOUR USER NAME]/Miniconda3:/c/Users/[YOUR USER NAME]/Miniconda3/Scripts:$PATH`
  * An example: `export PATH=/c/Users/Carmack/Miniconda3:/c/Users/Carmack/Miniconda3/Scripts:$PATH`
* Type `source .bash_profile`

Continue to [Downloading and Running MABE](#downloading-and-running-mabe)


## Mac OSX Guide to Installing and Configuring Dependencies

**1. Update OSX** to the latest version through the App Store

**2. Install or Update XCode** to the latest version through the App Store

**3. Install Python3**
* Download the Miniconda Python3 installer **into your home folder** from [https://conda.io/miniconda.html](https://conda.io/miniconda.html) the one called Python 3.x 64-bit, unless you know you need something else. 
* Open the terminal by finder or presseing COMMAND+Space: type `terminal` and press enter.
* In the terminal, type `bash Miniconda` and press the TAB key to finish the rest of the filename, then press enter.
* The installer will start, press enter key, q key (or read the license to the end), then type `yes` and press enter.
* It will ask if you want to prepend the install location to PATH; answer **`No`**
* Allow python to be activated by:
  * In the terminal, open the bash profile file by typing `open -a TextEdit ~/.bash_profile`
  * Add the following line at the top of the file `alias mcpython='export PATH="$HOME/Miniconda3/bin:$PATH"' #`
  * Save and close
* Restart the terminal
* Activate python by typing `mcpython`
* Install required packages by typing `conda install -y numpy matplotlib pandas scipy`

**4. Install Command Line Tools for XCode**
* Open a terminal
* type `xcode-select --install` and follow the prompts to install the command line tools.

Continue to [Downloading and Running MABE](#downloading-and-running-mabe)

## Linux Guide to Installing and Configuring Dependencies

If you're running linux, then most everything should be pretty easy.
* Make sure you have python3 available: in a terminal try `python --version` or `python3 --version` to check which version you have. Try both. If neither is v3, then install python3 by your favorite means.
* Make sure to install the required python packages listed under 'dependencies' at the top of this guide.
* Make sure you are running GCC at least v6.2 and the g++ package. If not, then upgrade by your favorite means: `gcc --version`.
* On modern Ubuntu, the install command is `sudo apt install aptitude` then `sudo aptitude install g++` though you may need to update first `sudo apt-get update`. We use the aptitude package manager here because we have experienced trouble with apt and apt-get failing to install a usable c++ compiler binary on modern Ubuntu. PRs appreciated if you can streamline this step.

Continue to [Downloading and Running MABE](#downloading-and-running-mabe)

## Downloading and Running MABE
In order to use MABE, you must first download the code from GitHub. In these instructions, you will simply be downloading the git repository. (If you want to be able to make git commits - don't worry if you don't know what that means - then you will want to follow the instructions here: [developer contributions](Contributing))
1. Go to the GitHub page for MABE: <a href="https://github.com/Hintzelab/MABE/">https://github.com/Hintzelab/MABE</a> 
2. Click on the button labeled "Clone or download" on the right side of the screen.
3. A drop-down menu will appear-- click on "Download ZIP"<BR>
4. This automatically downloads a compressed version of all of the MABE code.
5. When the download is complete, open it (it should appear at the bottom of the web browser, if not, you will need to find it in the downloads folder).
6. Once you open the download, you should see a single folder called "MABE-master". Drag this folder to your desktop (or where ever you would like to keep MABE on your computer.)

### Compiling Mabe
In order to run MABE, you must first create an executable by compiling the code. You can choose to compile MABE on the command line or with a program (i.e. an Interactive Development Environment or an IDE). IDEs know how to compile code and they can help edit code.

You should use the IDE option if you are on a PC and you want to be able to edit code.
You should use command line option if you are not on a PC and you just want to run MABE.

#### Compiling MABE on the command line

* Open the terminal ("Msys minGW-64 bit" on Windows) and navigate to MABE-master
* on the command line type:
<pre>python pythonTools/mbuild.py</pre>
or
<pre>python3 pythonTools/mbuild.py</pre>
depending on your python installation
* mbuild will compile MABE, when it's done, go to [running-mabe](#running-mabe)

#### Compiling MABE with an IDE

`mbuild` can be used create a project file for your editor of choice.<BR>
* Open the terminal ("Msys minGW-64 bit" on Windows) and navigate to MABE-master
* See the IDE options by running `python pythonTools/mbuild.py -h` where 'h' stands for 'help'.
* Now generate your project if using:
  * Visual Studio: `python pythonTools/mbuild.py -g vs`
  * XCode: `python pythonTools/mbuild.py -g xcode`
  * Dev-c++: `python pythonTools/mbuild.py -g devcpp`
  * and so on.
* Open the generated project file named `MABE.*` (the name will depend on the IDE) that now exists in the same folder by double-clicking it in a file browser or opening it from within your IDE.
* configure your IDE (if you are using visual studio, change x84 to x64 and change Debug to Release) 
* Using your IDE, start the compiler and create the executable. This is usually under the `Build` or `Project` menu and is usually called `Build`.
 
### Running MABE
Open the terminal ("Msys minGW-64 bit" on Windows). Navigate to the directory containing your MABE executable and enter the following on the command line:
<pre>./mabe</pre>
unless you are on a PC and compiled with visual studio, then it's:
<pre>x64/Release/mabe.exe</pre>
you should see:
<pre>

	MM   MM      A       BBBBBB    EEEEEE
	MMM MMM     AAA      BB   BB   EE
	MMMMMMM    AA AA     BBBBBB    EEEEEE
	MM M MM   AAAAAAA    BB   BB   EE
	MM   MM  AA     AA   BBBBBB    EEEEEE

	Modular    Agent      Based    Evolver


	https://github.com/HintzeLab/MABE


	for help run MABE with the "-h" flag (i.e. ./MABE -h).

Using Random Seed: 101

Building group with name space: root::

 building brains...
  found brain: root::
    ... building a CGP brain using root:: name space.
    ..... this brain requires genomes: root::  

 building genomes...
  found genome: root::
    ... building a Circular genome using root:: name space.

Finished Building Group: root::   Group name space: root::
  population size: 100     Optimizer: Simple     Archivist: LODwAP


  You are running MABE in run mode.

update: 0   max = 6.000000   ave = 1.810000
update: 1   max = 6.000000   ave = 2.780000
update: 2   max = 6.000000   ave = 3.420000
update: 3   max = 7.000000   ave = 3.750000
update: 4   max = 7.000000   ave = 4.170000
update: 5   max = 7.000000   ave = 4.400000
update: 6   max = 7.000000   ave = 4.760000
update: 7   max = 7.000000   ave = 4.920000
update: 8   max = 7.000000   ave = 5.190000
update: 9   max = 7.000000   ave = 5.480000
update: 10   max = 7.000000   ave = 5.540000
update: 11   max = 7.000000   ave = 5.800000
update: 12   max = 7.000000   ave = 5.730000
update: 13   max = 8.000000   ave = 5.750000
update: 14   max = 8.000000   ave = 5.750000
update: 15   max = 8.000000   ave = 5.890000
update: 16   max = 8.000000   ave = 5.900000
update: 17   max = 8.000000   ave = 5.950000
update: 18   max = 8.000000   ave = 6.070000
update: 19   max = 8.000000   ave = 6.150000
update: 20   max = 8.000000   ave = 6.090000
update: 21   max = 8.000000   ave = 6.320000
update: 22   max = 8.000000   ave = 6.540000
update: 23   max = 8.000000   ave = 6.750000
update: 24   max = 8.000000   ave = 6.760000
update: 25   max = 8.000000   ave = 6.910000
update: 26   max = 8.000000   ave = 6.910000
update: 27   max = 8.000000   ave = 7.000000
update: 28   max = 8.000000   ave = 7.080000
update: 29   max = 8.000000   ave = 6.910000
update: 30   max = 8.000000   ave = 7.080000
update: 31   max = 8.000000   ave = 7.140000
update: 32   max = 8.000000   ave = 7.230000
update: 33   max = 8.000000   ave = 7.170000
update: 34   max = 8.000000   ave = 7.230000
update: 35   max = 8.000000   ave = 7.140000
update: 36   max = 9.000000   ave = 7.290000
update: 37   max = 9.000000   ave = 7.360000
update: 38   max = 9.000000   ave = 7.230000
update: 39   max = 9.000000   ave = 7.360000
update: 40   max = 8.000000   ave = 7.200000
update: 41   max = 8.000000   ave = 7.190000
update: 42   max = 8.000000   ave = 7.180000
update: 43   max = 8.000000   ave = 7.180000
update: 44   max = 8.000000   ave = 7.200000
update: 45   max = 8.000000   ave = 7.060000
update: 46   max = 8.000000   ave = 6.960000
update: 47   max = 8.000000   ave = 6.910000
update: 48   max = 8.000000   ave = 6.900000
update: 49   max = 8.000000   ave = 6.740000
update: 50   max = 8.000000   ave = 6.540000
update: 51   max = 8.000000   ave = 6.650000
update: 52   max = 8.000000   ave = 6.810000
update: 53   max = 8.000000   ave = 6.730000
update: 54   max = 8.000000   ave = 6.580000
update: 55   max = 8.000000   ave = 6.590000
update: 56   max = 8.000000   ave = 6.700000
update: 57   max = 8.000000   ave = 6.750000
update: 58   max = 8.000000   ave = 6.780000
update: 59   max = 8.000000   ave = 7.020000
update: 60   max = 8.000000   ave = 6.920000
flushing LODwAP: using population[0] as Most Recent Common Ancestor (MRCA)
Most Recent Common Ancestor/Time to Coalescence was 0 updates ago.

</pre>

### Output Files
List the contents of this directory you will see two new files.
<pre> 
> ls
pop.csv  max.csv  mabe
</pre>
Open pop.csv in your editor of choice. You will see that the first line lists column names and the following lines list values. This file contains the average values for the population at various updates.
<pre>
genomeLength_AVE,optimizeValue_AVE,score_AVE,score_VAR,update
5000.000000,1.810000,1.810000,1.731212,0
4887.610000,5.540000,5.540000,0.957980,10
4770.280000,6.090000,6.090000,1.092828,20
4564.690000,7.080000,7.080000,1.205657,30
4813.360000,7.200000,7.200000,0.626263,40
4914.020000,6.540000,6.540000,1.058990,50
</pre>
Close pop.csv
### Generating Settings Files
Now that you can run MABE, you'll want to be able to change what happens when MABE runs. One way to do this is with settings files.<BR>
If you run MABE with the '-s' command line option, MABE will generate settings files.
<pre>./MABE -s</pre>
If you look at the contents of your directory now, you will see some new settings files. Settings files end with ".cfg" (which stands for configuration).<BR>
<pre>>ls<BR>
pop.csv  mabe  settings_organism.cfg
max.csv  settings.cfg  settings_world.cfg
</pre>
Open "settings.cfg" and you will see something like this:
<pre>
% GLOBAL
  initPop = 100                              # (string) initial population to start MABE (if it's a number then those many default organisms will be loaded. If it's a file name
                                             #    with .plf that population loader file is parsed
  mode = run                                 # (string) mode to run MABE in [run,visualize]
  outputDirectory = ./                       # (string) where files will be written
  randomSeed = 101                           # (int) seed for random number generator, if -1 random number generator will be seeded randomly
  updates = 50                               # (int) how long the program will run

% ARCHIVIST
  outputMethod = LODwAP                      # (string) output method, [LODwAP, SSwD, Default]

% ARCHIVIST_DEFAULT
  filePrefix = NONE                          # (string) prefix for files saved by this archivst. "NONE" indicates no prefix.
<etc...>
</pre>
The settings files contain all of the possible settings for MABE. Looking through these files is a great way to see what MABE can do. Changing values in these files will change the way that MABE runs.
### Loading Settings Files
If you want MABE to use the parameters settings from files, you must use the "-f" command line option.
<pre>
./mabe -f settings.cfg settings_organism.cfg settings_world.cfg
</pre>
or you could run:
<pre>
./mabe -f settings*
</pre>
If a parameter is defined in more than one file, the last instance of the variable will set the parameter. In this case, the order in which the files are listed would matter, and you would not be able to use "settings*".
### Command Line Settings
You can also set parameters on the command line using the "-p" command line option. For example, if you wanted to set the randomSeed to 102, popSize to 240 and the brainType to Wire, you could run the following:
<pre>./MABE -p GLOBAL-randomSeed 102 GLOBAL-initPop 250 BRAIN-brainType Human</pre>
You can use the "-f" and "-p" options together, parameters set on the command line will overwrite parameters set in files. Additionally, you can use the "-s" option with both "-f" and "-p". The settings files generated will contain the state of parameters after all files and the command line details have been read.
### Generating More Data
Run the following:
<pre>
./mabe -p GLOBAL-updates 200
</pre>
### Generating Graphs
Now that we have some more data, we can visualize this in a graph.<BR>In order to make graphs you will need to have Python and matplotlib (a graphing package for Python) installed.
You can find guides online to help install both of these. It is advisable to install the latest version of Python (version 3.0 or later as opposed to 2.x). Once you have Python and matplotlib, try running: 
<pre>python pythonTools/mgraph.py</pre>
(you may need to indicate python3 - i.e. python3 pythonTools/mgraph.py)
<BR>After a few seconds, you should see a couple of plots pop open showing your data.<BR>
[For more about graphing click here](MGraph)
### Go Forth! Do Science!
That's it, you are up and running. Do let us know what awesome things you do with MABE! Please contact us if you need any help or find any errors!


### Configuring Nano Text Editor for .cfg file syntax highlighting (mac/linux) [optional]
If you are using the Nano editor you can use the following configuration to allow for syntax highlighting (i.e. color text to make the config files easier to read).<BR>
Contributed by Anton Bernatskiy<BR><BR>
Add to your `cfg.nanorc`
```bash
# MABE .cfg syntax
syntax "cfg" "\.(cfg)$"
header "^\[[A-Za-z]+\]$"
color cyan "^[[:space:]]*[^=]*="
color brightcyan "^[[:space:]]*%.*$"
color red "[=;]"
color yellow "(^|[[:space:]])#([^{].*)?$"
```