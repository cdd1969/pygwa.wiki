# Tutorial 06: Detect Peaks in Hydrograph

For the evaluation of a damping effect of an aquifer on groundwater, the two parameters are of particular interest: signal (water-level hydrograph) magnitude damping and the shift in phase. These two parameters can be investigated by a comparison of corresponding peak (low/high water) values of canal- and groundwater-hydrographs. PyGWA has an instrument, that allows to detect high- and low-water peaks in a sinusoidal water-level timeseries.

In this tutorial we will learn how to detect peak values of a hydrograph in PyGWA with help of the example data-set.

##### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Additionally add node **Detect Peaks** and connect it with the "Read XLS.0".

<a href="https://cloud.githubusercontent.com/assets/14345411/12783776/b4ef66a6-ca83-11e5-9016-24648bf68178.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783776/b4ef66a6-ca83-11e5-9016-24648bf68178.png" width="30%" ></a>

##### Step 2
Now select the node "Detect Peaks.0". Within its *Node Controls* set correct values for *column* and *datetime* parameters. In this example we want to find peaks of a river hydrograph, therefore we select "River" and "Datetime" respectively (see screenshot). A plot pops up, which shows in green dot detected high-water extrema and in red - low-water extrema. Unfortunately, not every peak is detected (see screenshot). To fix that, proceed with **Step 3**

<a href="https://cloud.githubusercontent.com/assets/14345411/12783777/b4f2107c-ca83-11e5-9ff9-5a06e0673800.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783777/b4f2107c-ca83-11e5-9ff9-5a06e0673800.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783779/b816f9c0-ca83-11e5-9efe-699cf1002053.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783779/b816f9c0-ca83-11e5-9efe-699cf1002053.png" width="30%" ></a>

##### Step 3
Set appropriate *Peak Detection Params*, mainly parameter *order*. It defines the half of the distance (units is "number of data points") between possible peaks. Default *order=100* means that one peak is detected for every 100\*2=200 points. By in our example, the data is measured every 10 minutes, and from observing it visually (see [this tutorial][tutorial02]) we can say that tidal cycle is approximately 12 hours 24 minutes (12.42 hours), including 2 peaks. Thus the "time-distance" between two peaks is roughly 6 hours or 6\*60/10=36 data points. Therefore the correct setting for the parameter *order* will be an integer 36/2=18 (half of the distance). This value we set manually. Now click *Plot* button. Now all the peaks seem to be detected correctly, but additionally 3 red-lines are displayed. This is the **post-peak-detection period check**, which is a tool to double-check the correct peak-determination, by comparing the "time-distance" between two peaks with some user defined period (parameter *T*), withing the error range (parameter *hMargin*). In other words the "time-distance" between two peaks is compared with following formulation:

``` T/2 - hMargin <= "time-distance" <= T/2 + hMargin ```

or in our case

``` 12.42/2 - 1 <= "time-distance" <= 12.42/2 + 1 ```

If "time-distance" between two peaks does not meet this criteria, a red line is drawn between them and an item with actual "time-distance" (labeled "dt") is added to the legend (see screenshot). Moreover for each "error" an value 1 is added to the parameter *Errors* in the *Period Check Params*. This "errors" do not block the output, meaning that the peak-detection result can be accessed via terminal "peaks" of node **detectPeaks** even thought *Errors* > 0.

<a href="https://cloud.githubusercontent.com/assets/14345411/12783784/bb88834e-ca83-11e5-9e73-d414a136f579.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783784/bb88834e-ca83-11e5-9e73-d414a136f579.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783786/be59f526-ca83-11e5-896e-7c7d146904a6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783786/be59f526-ca83-11e5-896e-7c7d146904a6.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783787/be725c60-ca83-11e5-9160-b1e8aeb5f9fb.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783787/be725c60-ca83-11e5-9160-b1e8aeb5f9fb.png" width="30%" ></a>

##### Step 4
But let us get rid of this "time-distance" warnings. Since we don't want to change period *T* (12.42 h is the correct value), we can increase the *hMargin* from 1 hour to 2 hours. Now no more warnings appear.

<a href="https://cloud.githubusercontent.com/assets/14345411/12793474/1c5738aa-cab1-11e5-93c0-a452f51b9242.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12793474/1c5738aa-cab1-11e5-93c0-a452f51b9242.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12793475/1f94eae4-cab1-11e5-8ebe-077b459ada5e.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12793475/1f94eae4-cab1-11e5-8ebe-077b459ada5e.png" width="30%" ></a>

##### Step 5
Finally we will inspect the result, by connecting the node **QuickView** and opening the *Table View*. We have a table with following 9 columns and 67 rows.

Columns:
- **N**: number of the tidal cycle
- **ind_min**: index of the current low-water peak value within the original hydrograph array.
- **ind_max**: index of the current high-water peak value within the original hydrograph array.
- **time_min**: date-time of the current low-water peak.
- **time_max**: date-time of the current high-water peak.
- **val_min**: actually the value of the current low-water peak.
- **val_max**: actually the value of the current high-water peak.
- **time_diff**: is the time-difference between *max* and *min* peaks
- **check**: flag showing if the criteria mentioned in [step 4] is met.

Rows:
- number of low/high-water pairs


<a href="https://cloud.githubusercontent.com/assets/14345411/12793476/21a31914-cab1-11e5-8dc8-33accc8c1ace.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12793476/21a31914-cab1-11e5-8dc8-33accc8c1ace.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12793479/246354ac-cab1-11e5-8cf4-5db5bdd496c6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12793479/246354ac-cab1-11e5-8cf4-5db5bdd496c6.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>