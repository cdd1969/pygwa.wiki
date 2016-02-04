# Tutorial 07: Scatter Plot "River Water-level VS Well Groundwater-level"

This tutorial describes how to create a scatter plot of river water-level versus corresponding groundwater-level values.

**Algorithm**:
- load data (step 1)
- detect high/low-water peaks for river hydrograph (step 1)
- pick groundwater-level of the investigated well corresponding with each river peak (step 2, step 3)
- plot scatter field (alternatively plot "overheads") (step 4, step 5)

##### Step 1
Load the test data and detect peaks of river hydrograph as described in [this tutorial][tutorial06].

<a href="https://cloud.githubusercontent.com/assets/14345411/12815729/6d8612c2-cb48-11e5-8232-a906bbac33d1.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815729/6d8612c2-cb48-11e5-8232-a906bbac33d1.png" width="30%" ></a>

##### Step 2
In order to pick groundwater-level values of wells corresponding with each river peak, add node of type **pickEqualDates**. New node has two input terminals: "datePattern" and "toPick".
- Connect terminal "datePattern" with data-set, that contains the datetime of interest (in our case it is datetime of the river peaks). So connect it with node "detectPeaks_ts.0"
- Connect terminal "toPick" with data-set, from which we will extract the values of interest. Connect it with node "readXLS.0". Note: on the screenshot it has been done via node **pipe** to enhance flowchart's readability.

Now select the node "pickEqualDates.0" and select *datetime \<datePattern\>* and *datetime \<toPick\>* within its *Node Controls*. In this example we will investigate low-water peaks, therefore in *datetime \<datePattern\>* position "time_min" is selected.

<a href="https://cloud.githubusercontent.com/assets/14345411/12815730/6d9e60e8-cb48-11e5-9142-dfb0ca424840.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815730/6d9e60e8-cb48-11e5-9142-dfb0ca424840.png" width="30%" ></a>


##### Step 3
Lets take a look at the results produced by node "pickEqualDates.0". To do that you may connect the node "QuickView.0" (you can destroy terminal connection by selecting it with left mouse click and pressing "delete" on your keyboard) to node "pickEqualDates.0", and click *View Table*. Notice, that every row now represents a moment in time when a low-water peak occurs in "River".


<a href="https://cloud.githubusercontent.com/assets/14345411/12815732/6dab19e6-cb48-11e5-90b4-f1ddb9839e76.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815732/6dab19e6-cb48-11e5-90b4-f1ddb9839e76.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12815779/c0cf35e4-cb48-11e5-9381-1fd59acf0da3.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815779/c0cf35e4-cb48-11e5-9381-1fd59acf0da3.png" width="30%" ></a>

##### Step 4
To view scatter plot you may choose the most general option and add node **ScatterPlot**. Then connect it to "pickEqualDates.0" and click "Plot" button. A new window with scatter-plot widget appears (for usage details see [pyqtgraph PlotWidget desccription][pyqtgraph_plotwidget]).

Alternatively use specially designed node, which is described in **step 5**


<a href="https://cloud.githubusercontent.com/assets/14345411/12815731/6da8d9a6-cb48-11e5-850d-38c111a3e693.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815731/6da8d9a6-cb48-11e5-850d-38c111a3e693.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12815804/f6a645d6-cb48-11e5-8802-233c1af60a73.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815804/f6a645d6-cb48-11e5-8802-233c1af60a73.png" width="30%" ></a>

##### Step 5
Add node **plotGWLvsWL**, connect it to "pickEqualDates.0". Then choose "River" for *X:River WL* and "Well\_1" for *Y:Well GWL* parameters. Finally hit *Plot* button (if you want to plot "overheads" vs River WL instead of Well GWL vs River WL, check parameter *plot overheads* before plotting). Fill free to add trendline, change marker style, marker size, title and other params in sub-menu *Plot parameters*.
In this tutorial we will focus only on investigating "Well\_1".

<a href="https://cloud.githubusercontent.com/assets/14345411/12815826/2206901e-cb49-11e5-9f6c-f24081e022c5.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815826/2206901e-cb49-11e5-9f6c-f24081e022c5.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12815735/71dcdc7a-cb48-11e5-8ead-e83fdbefdc4a.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815735/71dcdc7a-cb48-11e5-8ead-e83fdbefdc4a.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12815734/71dc9f44-cb48-11e5-8344-68ddabccfb27.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12815734/71dc9f44-cb48-11e5-8344-68ddabccfb27.png" width="30%" ></a>

[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>
[tutorial06]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-06:-Detect-Peaks-in-Hydrograph>
[pyqtgraph_plotwidget]: <http://www.pyqtgraph.org/documentation/widgets/scatterplotwidget.html>
[serfes91]: <my_link>