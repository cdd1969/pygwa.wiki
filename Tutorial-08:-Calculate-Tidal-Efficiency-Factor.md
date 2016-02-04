# Tutorial 08: Calculate Tidal Efficiency Factor

...

#### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Add two nodes of type **detectPeaks_ts** (they are named as "peak_river" and "peak_gw1" on the screenshot below) and detect peaks for "River" and "Well\_1" (see [this tutorial][tutorial06] for details)

<a href=""><img src="" width="30%" ></a>

#### Step 2
Now we need to match peaks of "River" and "Well_1", or in other words for each peaks that occurs in "River" find corresponding peak in "Well_1" (note, that corresponding peaks will most likely have time-delay). Add a new node **matchpeaks** and connect the input terminals. In this example we would like to consider groundwater peaks matched to a river peak if:
- the well low-water peak has closest time to river low-water peak
- we consider searching well peaks that have time-delay up to 1 hour regarding river low-water peak.

Select the node and proceed with setting parameters^ *Match Option* - "Closest Time"; *Match Column* - "time_min"; *side* - "right (>=t)", *use_window* - True; *window* - "1". Also add **QuickView** node to view the results of matching. Result is a table with following columns:
- **N**:
- **ind_min**:
- **ind_max**:
- **time_min**:
- **time_max**:
- **val_min**:
- **val_max**:
- **tidehub**:
- another 8 columns with prefix **md_**


<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>
<a href=""><img src="" width="30%" ></a>





[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial06]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-06:-Detect-Peaks-in-Hydrograph>