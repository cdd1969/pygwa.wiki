# Tutorial 06: Detect Peaks in Hydrograph

This tutorial describes how to detect low-water and high-water peaks in a given hydrograph.

##### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Additionally add node **detectPeaks_ts** and connect it with "readXLS.0".

<a href="https://cloud.githubusercontent.com/assets/14345411/12783776/b4ef66a6-ca83-11e5-9016-24648bf68178.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783776/b4ef66a6-ca83-11e5-9016-24648bf68178.png" width="30%" ></a>

##### Step 2
Now select node "detectPeaks_ts.0" and within its *Node Controls* set correct values for *column* and *datetime* parameters. In this example we want to find peaks of river hydrograph, thus selecting "River" and "Datetime" respectively (see screenshot). A plot pops up, which shows in green dot detected high-water extrema and in red - low-water extrema. Unfortunately, not every peak is detected (see screenshot). To fix that, proceed with **Step 3**

<a href="https://cloud.githubusercontent.com/assets/14345411/12783777/b4f2107c-ca83-11e5-9ff9-5a06e0673800.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783777/b4f2107c-ca83-11e5-9ff9-5a06e0673800.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783779/b816f9c0-ca83-11e5-9efe-699cf1002053.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783779/b816f9c0-ca83-11e5-9efe-699cf1002053.png" width="30%" ></a>

##### Step 3
Set appropriate *Peak Detection Params*, mainly parameter *order*. It defines the half of the distance (units is "number of data points") between possible peaks. Default *order=100* means that one peak is detected for every 100\*2=200 points. By in our example, the data is measured every 10 minutes, and from observing it visually (see [this tutorial][tutorial02]) we can say that tidal cycle is approximately 12 hours 24 minutes (12.42 hours), including 2 peaks. Thus the "time-distance" between two peaks is roughly 6 hours or 6\*60/10=36 data points. Therefore the correct setting for the parameter *order* will be an integer 36/2=18 (half of the distance). This value we set manually. Now click *Plot* button. Now all the peaks seem to be detected correctly, but additionally 3 red-lines are displayed. This is the **post-peak-detection period check**, which is a tool to double-check the correction peak-determination, by comparing the "time-distance" between two peaks with some user defined period (parameter *T*), withing the error range (parameter *hMargin*). In other words the "time-distance" between two peaks is compared with following formulation:

``` T/2 - hMargin <= "time-distance" <= T/2 + hMargin ```

To be continued....

<a href="https://cloud.githubusercontent.com/assets/14345411/12783784/bb88834e-ca83-11e5-9e73-d414a136f579.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783784/bb88834e-ca83-11e5-9e73-d414a136f579.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783786/be59f526-ca83-11e5-896e-7c7d146904a6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783786/be59f526-ca83-11e5-896e-7c7d146904a6.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783787/be725c60-ca83-11e5-9160-b1e8aeb5f9fb.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783787/be725c60-ca83-11e5-9160-b1e8aeb5f9fb.png" width="30%" ></a>

##### Step 4
blah blah blah

[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>
[serfes91]: <my_link>