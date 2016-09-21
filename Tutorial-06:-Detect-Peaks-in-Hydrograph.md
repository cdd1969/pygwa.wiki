# Tutorial 06: Detect Peaks of a Hydrograph

For the evaluation of a damping effect of an aquifer on groundwater, the two parameters are of particular interest: signal (water-level hydrograph) magnitude damping and the shift in phase. These two parameters can be investigated by a comparison of corresponding peak (low/high water) values of canal- and groundwater-hydrographs. PyGWA has an instrument, that allows to detect high- and low-water peaks in a sinusoidal water-level timeseries.

In this tutorial we will learn how to detect peak values of a hydrograph in PyGWA with help of the example data-set.

***

##### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Additionally add node **Detect Peaks** and connect it with the "Read XLS.0".

<a href="https://cloud.githubusercontent.com/assets/14345411/12783776/b4ef66a6-ca83-11e5-9016-24648bf68178.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783776/b4ef66a6-ca83-11e5-9016-24648bf68178.png" width="30%" ></a>

##### Step 2
Now select the node "Detect Peaks.0". Within its *Node Controls* set correct values for *data* and *datetime* parameters. In this example we want to find peaks of a river hydrograph, therefore we select "River" for the *data* parameter. Click the *Plot* button, a new window pops up showing the detected peaks.

<a href="https://cloud.githubusercontent.com/assets/14345411/12783777/b4f2107c-ca83-11e5-9ff9-5a06e0673800.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783777/b4f2107c-ca83-11e5-9ff9-5a06e0673800.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783779/b816f9c0-ca83-11e5-9efe-699cf1002053.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783779/b816f9c0-ca83-11e5-9efe-699cf1002053.png" width="30%" ></a>

##### Step 3
To control the distance between the detected peaks set appropriate *Peak Detection Params*: parameters *T* (awaited period of the sinusoidal signal) and the *dt* (period correction). These two parameters serve as a more convenient definition of the original-function's parameter *order* (see [scipy documentation][scipy_extrema]), which is calculated automatically. 

Note that the node "Detect Peaks" has the *Plausibility Check Params* section. After the peaks are detected, the  "time-distance" between them is controlled. It is controlled in three separate sessions consequently:

1. between two neighbor MIN-MIN peaks
2. between two neighbor MAX-MAX peaks 
3. between two neighbor peaks (regardless if it is MIN or MAX)

If the actual "time-distance" between the peaks exceeds allowed borders (which are controlled with *Valid Period...* parameters), then a warning message will be shown on a plot. This is useful to check the results of the peak detection. 

*Note: this warnings do not affect the results in any manner. They just point out possible problems.*

<a href="https://cloud.githubusercontent.com/assets/14345411/12783784/bb88834e-ca83-11e5-9e73-d414a136f579.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783784/bb88834e-ca83-11e5-9e73-d414a136f579.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783786/be59f526-ca83-11e5-896e-7c7d146904a6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783786/be59f526-ca83-11e5-896e-7c7d146904a6.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12783787/be725c60-ca83-11e5-9160-b1e8aeb5f9fb.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12783787/be725c60-ca83-11e5-9160-b1e8aeb5f9fb.png" width="30%" ></a>

##### Step 4
Now we can examine the detected peaks in two different tables. The node provides two output terminals "raw" and "peaks". The first one ("raw") contains a table with the raw results before constructing the tidal cycles (each cycle consists of a MIN-MAX pair), where the second one ("peaks") -- a table with peaks that are already combined into tidal cycles. For the further processing you will be mostly interested in the "final" results -- namely the table in terminal "peaks".

Finally we will inspect the result by connecting a node **Quick View** to the terminal "peaks" and opening the *Table View*. We have a table with following 10 columns and 34 rows.

Columns:
- **N**: number of the tidal cycle
- **ind_min**: index of the current low-water peak value within the original hydrograph array.
- **ind_max**: index of the current high-water peak value within the original hydrograph array.
- **time_min**: date-time of the current low-water peak.
- **time_max**: date-time of the current high-water peak.
- **val_min**: actually the value of the current low-water peak.
- **val_max**: actually the value of the current high-water peak.
- **time_diff**: is the time-difference between *max* and *min* peaks
- **tidal_range**: difference between *max* and *min* values.
- **name**: name of the original signal hydrograph (used for to automatize further processing)

Rows:
- number of constructed tidal cycles (low/high-water pairs)


<a href="https://cloud.githubusercontent.com/assets/14345411/12793476/21a31914-cab1-11e5-8dc8-33accc8c1ace.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12793476/21a31914-cab1-11e5-8dc8-33accc8c1ace.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12793479/246354ac-cab1-11e5-8cf4-5db5bdd496c6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12793479/246354ac-cab1-11e5-8cf4-5db5bdd496c6.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>
[scipy_extrema]: <http://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.argrelextrema.html>