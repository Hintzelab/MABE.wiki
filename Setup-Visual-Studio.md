First you need to download MABE.<BR>
If you have not already done so, click [here.](Installation-and-getting-started-with-MABE#download-mabe)
<BR><BR>
Once you have the code on your computer:
<OL>
<LI> open Visual Studio (you will need a version with supports c++11 i.e. Visual Studio 15 Community).
<LI> in the "File" menu, click on "New" and then "Project from Existing Code"
<LI> make sure that the project type is set to Visual C++
<LI> click next
<LI> set "Project file location" to the local copy of MABE
<LI> set "Project name" to MABE
<LI> click next
<LI> under "Project Type" set Console application project
<LI> click finish
<LI> in the menus at the top of the screen change "Debug" to "Release"
<LI> in the menus at the top of the screen change "x86" to "x64"
<LI> click on "Build" (4th main option from the left)
<LI> select "Build Solution"
<LI> ... this should generate "x64/Release/MABE.exe", the executable file
</OL>
###Copy MABE to a more useful location
<OL>
<LI> make a new folder where you would like to run MABE (this is where MABE will write files by default)
<LI> copy MABE.exe from x64/Release to your new folder.
<LI> using the command line, navigate to your new folder and run:
<pre>
./MABE.exe
</pre>
<LI> MABE should run and exit after 20 updates. 
</OL>
You can now return to the [Installation and getting started Quick start guide](Installation-and-getting-started-with-MABE#running-mabe)

<b>since you are windows, where the quick start guide tells you to use ./MABE to run MABE, you will use ./MABE.exe</b>
