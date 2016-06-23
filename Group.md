A Group is a container class which holds a population of [organisms](Organisms), an [optimizer](Optimizers) and, an [archivist](Archivists).

Optimizer<BR>
If the [world](Worlds) being used is a single generation world then the groups optimizer will determine how each subsequent population is constructed. If the world being used is a multi generation world, then the optimizer may be ignored (depending on the reproduction scheme of the world).

---
###Interface:
<DL>
<DT><Pre>bool archive(int flush = 0);</pre>
<DD>Calls archivist->archive()
<DT><Pre>void optimize();</Pre>
<DD>Calls optimizer->optimize()
