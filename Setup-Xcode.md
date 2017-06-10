First you need to download MABE.<BR>
If you have not already done so, click [here.](Installation-and-getting-started-with-MABE#download-mabe)
<BR><BR>
Once you have the code on your computer:
<OL>
<LI> Open XCode
<LI> Normally XCode opens with the dialog that asks you what you want. Choose "Make a new Project". If it isn't showing you that dialog, goto the menu File->New->Project.
<LI> In the project setup menu, choose OSX->Applications->Command Line Tool
<LI> Add a product name ... this is the name of your project
<LI> As Language, choose C++
<LI> Hitting next will lead you to a file browser (Finder) which lets you choose where to save the Project - do that!
<LI> Tada, an empty Project opens
<LI> right click (or control click) the main.cpp file in the file window on the right, and choose "Show in Finder"
<LI> now you have a Finder window open with the folder that contains the main.cpp file and this is where all the files from MABE need to be copied into. Simply drag and drop all files from the MABE folder into this new folder, override the main.cpp
<LI> Now you need to add all files to the XCode Project, select all files except the main.cpp and drag them into the XCode files, there is a dialog now that asks you a couple of things, choose: Add Folders -> Create Groups, and Add to Targets, the other two (copy items if needed, and Create folder references) should not be chosen) 
</OL>