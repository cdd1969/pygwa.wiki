# Tutorial 07: Scatter Plot "River Water-level VS Well Groundwater-level"

This tutorial describes how to ...

**Algorithm**:
- load data (step 1)
- detect high/low-water peaks for river hydrograph (step 1)
- pick groundwater-level of the investigated well corresponding with each river peak (step 2, step 3)
- plot scatter field (alternatively plot "overheads") (step 4, step 5)

##### Step 1
Load the test data and detect peaks of river hydrograph as described in [this tutorial][tutorial06].

<a href=""><img src="" width="30%" ></a>

##### Step 2
In order to pick groundwater-level values of wells corresponding with each river peak, add node of type **pickEqualDates**. New node has two input terminals: "datePattern" and "toPick".
- Connect terminal "datePattern" with data-set, that contains the datetime of interest (in our case it is datetime of the river peaks). So connect it with node "detectPeaks_ts.0"
- Connect terminal "toPick" with data-set, from which we will extract the values of interest. Connect it with node "readXLS.0". Note: on the screenshot it has been done via node **pipe** to enhance flowchart's readability.

Now select the node "pickEqualDates.0" and select *datetime \<datePattern\>* and *datetime \<toPick\>* within its *Node Controls*. In this example we will investigate low-water peaks, therefore in *datetime \<datePattern\>* position "time_min* is selected.

<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>

##### Step 3
Lets take a look at the results produced by node "pickEqualDates.0". To do that you may connect the node "QuickView.0" (you can destroy terminal connection by selecting it with left mouse click and pressing "delete" on your keyboard) to node "pickEqualDates.0", and click *View Table*. Notice, that every row now represents a moment in time when a low-water peak occurs in "River".


<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>

##### Step 4
In this tutorial we will focus only on investigating "Well\_1". 

<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>

##### Step 5
<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>

[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>
[tutorial06]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-06:-Detect-Peaks-in-Hydrograph>
[serfes91]: <my_link>