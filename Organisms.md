An organism is a container. Organisms contain one or more [genome](Genomes) and one or more [brain](Brains) along with methods to produce offspring and track lineages.

### Organisms contain:
<UL>
<LI>ID - a unique identifier
<LI>Brains - a list of brains beloinging to this organism
<LI>Genomes - a list of genomes beloinging to this organism
<LI>dataMap - a <a href="DataMap">DataMap</a> used to store data for output
<LI>timeOfBrith - when was this organism created
<LI>timeOfDeath - when did this orgranism die?
<LI>alive - is this organism currently alive
<LI>ancestors - list of the IDs belonging to ancesters of this organism (which ancesters exactly is determined by the optimizer)
<LI>parents - a list pointing to this organisms parent(s)
</UL>

<H3>Organism interface</H3>
<DL>
<DT><pre>shared_ptr&lt;Organism> makeMutatedOffspringFrom(shared_ptr&lt;Organism> parent)</pre>
<DD>creates an new organism by copying the parents genome and then applying mutations.
<DT><pre>shared_ptr&lt;Organism> makeMutatedOffspringFromMany(vector&lt;shared_ptr&lt;Organism>> from)</pre>
<DD>creates a new organism by combining features from the parents and applying mutations.
</DL>

<H3>Genetic Markers</H3>
We plan to add genetic markers (currently under development in SexyOptimizer) to organisms at some point.
