### THIS PAGE IS OUT OF DATA, BERRY WORLD HAS ADDITIONAL FEATURES (SUCH AS MAPS) WHICH ARE NOT SHOWN HERE

Berry World allows investigation of topics related to foraging, intensive contrast(win stay/lose shift).
<BR><BR>
Berry World defines a grid. Each space on the grid is either:
<UL>
<LI>food (of which there are 8 types)
<LI>wall
<LI>empty
</UL>
<BR>
Organisms are allowed some number of world updates to move around the world and consume food.
On a world update an organism may move forward one grid space, turn 45 degrees left or right or attempt to eat at their location (if there is no food at their location, this is a wasted action).
An organism receives a "reward" each time they eat a food (depending on the type of food) which may be negative (poison). They pay a switch cost when every the eat a food of a different type. If an organism eats food at a location and  moves off of that location, a new random food is placed at that location (users can change the replacement ratios and also allow for no replacement). Walls are impenetrable. Attempts to move into walls will have no effect.
<BR><BR>
Some of the features of berry world:
<DL>
<DT>worldX and worldY
<DD>size of the world
<DT>border walls
<DD>if border walls are on, then the world is bound by walls (a closed room). If border walls are off then the world is toridle and the organism is not aware of the seams.
<DT>make random walls
<DD>add some number of random walls to the world.
<DT>foot types
<DD>number of diffrent types of food in the world (default 2, generally thought of as red and blue berries)
<DT>food rewards
<DD>The reward for each type of food is set by the user (default all food rewards are 1)
<DT>task switching cost
<DD>a task switching cost is paid every time an organism switches from eating one food source to another (default 1.4). If the reward for food1(red) and food2(blue) were one each and the task switching cost was 1.4, than if an organism ate red, red, red, blue, blue, red  they would gain 1 * 5 for food and pay 1.4 * 2 for switches; resulting in a score of (5 - 2.8 =) 2.2.
<DT>allow move and eat
<DD>if true, an organism can move and eat in the same world update, if false, an organism can either move or eat in a single world update.
<DT>food replacement ratios
<DD>changes the rules for how empty grid squares are filled with food. 