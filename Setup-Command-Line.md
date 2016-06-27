First you need to download MABE.<BR>
If you have not already done so, click [here.](Installation-and-getting-started-with-MABE#download-mabe).
In addition, you must have a working version of python (we recommend that you use the latest version/3.0 or later)
<BR><BR>
Once you have the code on your computer:
<OL>
<LI> navigate to the directory where you saved the code.
<LI> copy the following command to the command line and press enter. 
<pre>python PythonTools/MBuild.py</pre>
<i>MABE takes a minute or two to compile, so now might be a good time to grab a cup of coffee.</i>
<LI> that's it, you're ready to start doing science.
</OL>
###Getting a c++ Compiler
If MABE did not compile, this means that your compiler is either missing or out of date. Check the internet for instructions of installing/updating your c++ compiler and then repeat the process outlined in "Compiling MABE"
###Customizing MABE
If you wish to customize your MABE executable (either to remove unneeded functions, or add non-default functions) you can do so by editing the build_options.txt file (in the main directory). For more on [MBuild click here](MBuild) 
###Copy MABE to a more useful location
You should now see MABE if you list the contents of this directory.<BR>
Before we run MABE, we will make a new directory and move MABE into that directory. Run the following commands on the command line:<BR>
<pre>cd ..
mkdir learningMABE
cd learningMABE
cp ../BasicMarkovBrainTemplate-master/MABE .
</pre>
Note, if you are on a windows computer, these commands will be different and you are probably better off using a file browser (because, you know, windows).
