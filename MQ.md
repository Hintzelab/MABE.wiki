MQ helps with setting up runs.

MQ uses a contions file (MQ_conditions.txt) by default. This file will look something like this:

<pre>
&#35; Lines starting with &#35; are ignored

&#35; REPS = [FIRST REP] [LAST REP]
REPS = 101 103

&#35; VAR = [SHORT NAME]    [REAL NAME]     [conditon1,condition2,etc.]
&#35; Short name is used in this file, and also determines output directory names
VAR = TSK       WORLD_BERRY-taskSwitchingCost   1.0,3.0
VAR = RF1       WORLD_BERRY-rewardForFood1      0.50,1.00
&#35;VAR = RF2      WORLD_BERRY-rewardForFood2      0.50,0.75

&#35; EXCEPT = [SHORT NAME]=[condition],[SHORT NAME]=[condition],etc.
&#35; If all name/condition pairs are met for any EXCEPT, then that combination will not be run.
EXCEPT = TSK=3.0,RF1=0.50
&#35;EXCEPT = TSK=3.0,RF2=0.75


-----

&#35; JOBNAME will be appended before condition (C*) identifier - if "NONE" then job will have not JOBNAME
JOBNAME = NONE

&#35; EXECUTABLE is the name of program to run, may include a path
EXECUTABLE = ./MABE
&#35;EXECUTABLE = MABE.exe
</pre>

MQ, generates all possible combinations of the VARs, and then removes and combinations from this list that meet the conditions of any of the EXCEPT lines.
<BR>
MQs default behavior is to simply report what combination it will run. a -run (-runLOCAL or -runHPCCLJ) needs to be used to actually run the jobs. the -noRun option can be used if you wish to see the commands that MQ will generate without actually running the jobs.
<BR>
#-runQSUB
In this mode (WHICH NEEDS TO BE WRITTEN), MQ sets up jobs using qsub.
#-runHPCCLJ
In this mode, MQ sets up jobs to run on the HPCC using longjob (https://wiki.hpcc.msu.edu/pages/viewpage.action?pageId=13865756). These jobs are run on scratch... it's detailed and one day I shall come back here and explain it.
