### Neuron Gate
[[images/BRAINS/NEURON_GATE.png]]

<table style="width:100%">
  <tr>
    <td>Th</td>
    <td>Threshold</td> 
    <td>evolvable - user sets range or, set by node</td>
  </tr>
  <tr>
    <td>ThT</td>
    <td>Threshold Type</td> 
    <td>evolvable - if allowed by user</td>
  </tr>
  <tr>
    <td>CCh</td>
    <td>Current Charge Type</td> 
    <td>determined by inputs</td>
  </tr>
  <tr>
    <td>DR</td>
    <td>Decay Rate</td> 
    <td>evolvable - user sets range</td>
  </tr>
  <tr>
    <td>Ch</td>
    <td>Delivery Charge</td> 
    <td>evolvable - user sets range or, set by node</td>
  </tr>
  <tr>
    <td>~E</td>
    <td>Error In Delivery Charge</td> 
    <td>set by user</td>
  </tr>
  <tr>
    <td>DChB</td>
    <td>Delivery Charge Behavior</td> 
    <td>evolvable - user sets range</td>
  </tr>
  <tr>
    <td>CoD</td>
    <td>Cost of Decay</td> 
    <td>set by user</td>
  </tr>
  <tr>
    <td>CoC</td>
    <td>Cost of Delivery Charge</td> 
    <td>set by user</td>
  </tr>
</table>

On each Update the values of all inputs (solid arrows) are added to CCh which is then reduced by DR. If CCh is more extreme then Th then the neuron will fire and deliver Ch to the output (thick solid arrow). Ch is reduced by a random number between 0 and ~E before being delivered. When the neuron fires, the DChB determines an additional action to be taken.

Possible DChB actions:
<UL>
<LI>Set CCh to 0
<LI>CCh = CCh - Ch
<LI>CCh = CCh / 2
</UL>

<H3> wiring Threshold and/or Delivery Charge to nodes </H3>
As indicated by the dashed arrows, the user may forgo setting Threshold and or Delivery Charge ranges, and opt instead to let these values be determined directly from nodes. This allows for plasticity as the function of the neuron can change during an organisms lifetime.

### Threshold Type
By default neurons will fire only when Current Charge is  more extreme than Threshold (i.e. if Threshold is positive, Current Charge must be greater, if Threshold is negative, Current Charge must be less). If a user wishes they may also allow for neurons which fire when Threshold is more extreme then Current Charge. In another words, neurons that will fire unless a signal inhibits them.