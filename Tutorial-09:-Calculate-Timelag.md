# Tutorial 09: Calculate Timelag

...

#### Step 1
Since a Tidal Efficiency factor is needed to calculate Timelag according to Erskine 1991, this tutorial will start from repeating the steps described in [tidal-efficiency-tutorial][tutorial08] (alternatively you may load [this][tutorial08_fc] flowchart).
Load the test data as described in the [first tutorial][tutorial01]. Add two nodes of type **detectPeaks_ts** (they are named as "peak_river" and "peak_gw1" on the screenshot below) and detect peaks for "River" and "Well\_1" (see [this tutorial][tutorial06] for details)

<a href=""><img src="" width="30%" ></a>

#### Step 2
Now we need to load additional data-set: river measurement but made more frequent than ground-water

[tutorial08]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-08:-Calculate-Tidal-Efficiency-Factor>