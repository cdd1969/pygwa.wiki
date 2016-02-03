# Tutorial 06: Detect Peaks in Hydrograph

This tutorial describes how to detect low-water and high-water peaks in a given hydrograph.

##### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Additionally add node **detectPeaks_ts** and connect it with "readXLS.0".

<a href=""><img src="" width="30%" ></a>

##### Step 2
Now select node "detectPeaks_ts.0" and within its *Node Controls* set correct values for *column* and *datetime* parameters. In this example we want to find peaks of river hydrograph, thus selecting "River" and "Datetime" respectively (see screenshot). A plot pops up, which shows in green dot detected high-water extrema and in red - low-water extrema. Unfortunately, not every peak is detected (see screenshot). To fix that, set appropriate *Peak Detection Params*, mainly parameter *order*. It defines the half of the distance (units is "number of data points") between possible peaks. By default *order=100* meaning that one peak is detected for every 100\*2=200 points. By in our example, the data is measured every 10 minutes, and from observing it visually (see [this tutorial][tutorial02]) we can say that tidal cycle is approximately 12 hours 24 minutes (12.42 hours), including 2 peaks. Thus the "time-distance" between two peaks is roughly 6 hours or 6\*60/10=36 data points. Therefore the correct setting for the parameter *order* will be an integer 36/2=18 (half of the distance). This value we set manually. Now click *Plot* button.

<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>

[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>
[serfes91]: <my_link>