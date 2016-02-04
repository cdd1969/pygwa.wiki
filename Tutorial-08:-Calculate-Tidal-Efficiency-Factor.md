# Tutorial 08: Calculate Tidal Efficiency Factor

...

#### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Add two nodes of type **detectPeaks_ts** (they are named as "peak\_river" and "peak\_gw1" on the screenshot below) and detect peaks for "River" and "Well\_1" (see [this tutorial][tutorial06] for details)

<a href=""><img src="" width="30%" ></a>

#### Step 2
Now we need to match peaks of "River" and "Well\_1", or in other words for each peaks that occurs in "River" find corresponding peak in "Well\_1" (note, that corresponding peaks will most likely have time-delay).


<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>





[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial06]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-06:-Detect-Peaks-in-Hydrograph>