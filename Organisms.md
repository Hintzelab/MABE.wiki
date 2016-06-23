An organism is a container for a [genome](Genomes) and a [brain](Brains) along with methods to produce offspring and track lineage.

###Organism Variables:
<UL>
<LI>ID - a unique identifier
<LI>dataMap - a <a href="Utility-DataMap">DataMap</a> used to store data for output
<LI>timeOfBrith and timeOfDeath
<LI>alive - is this organism currently alive
<LI>ancestors - list of the IDs of organisms in the last intervals data files who are ancestors of this organism
<LI>parents - a list of pointers to this organism's parent(s)
</UL>
###Organism interface
<DL>
<DT><pre>shared_ptr&lt;Organism> makeMutatedOffspringFrom(shared_ptr&lt;Organism> parent)</pre>
<DD>creates an new organism by copying the parents genome and then applying mutations.
<DT><pre>shared_ptr&lt;Organism> makeMutatedOffspringFromMany(vector&lt;shared_ptr&lt;Organism>> from)</pre>
<DD>creates a new organism by combining features from the parents and applying mutations.
</DL>