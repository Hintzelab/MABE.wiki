###"all" lists
Let's consider the case where the worlds "repeats" parameter is set to 5. This means that organisms will be evaluated 5 times per generation. "all" lists provide an interface to data maps to allow this information to be maintained.<BR><BR>
When a DataMap contains a key that starts with "all" (e.g. allscore, allfood, etc.) this signifies that that key refers to a list (created with DataMap::Append()) of values. In the case of "allscore" this is a list of scores, where each entry was generated from a separate world evaluation.<BR><BR>
The Archivist is aware of "all" lists and when it finds an all list will attempt to create the corresponding single value (i.e. the "average" of the values in the all list).
<i>
<BR><BR>From a code writing stand point: This means that if, in a world you have this line:
</i>
<pre>
org->dataMap.Append("allscore", total_eaten);
</pre>
<i>
Then when you generate files, you will see "allscore" (a list of totals), but also "score" (the average of the values in "allscore").
</i>
