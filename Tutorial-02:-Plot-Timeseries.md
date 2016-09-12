# Tutorial 02: Plot Timeseries

It is always good to inspect the timeseries data visually for its plausibility. Sometimes the measuring device fails causing NaN values or an instantaneous water-level change. Moreover it may be useful to compare timeseries by plotting them together (e.g . see the dumping effect of the aquifer for wells located further away from the shore line). In this tutorial we will load groundwater head timeseries data of three observation wells and plot them on a single canvas. It is shown how to make the plotting in two different ways (method 1 and 2). Method 1 is really quick and convenient, however lacks some features that are included in method 2.

##### Step 1
Load the test data as described in the [first tutorial][tutorial01].

<a href="https://cloud.githubusercontent.com/assets/14345411/12719468/677348c8-c8f5-11e5-83e3-14c5ded285ad.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719468/677348c8-c8f5-11e5-83e3-14c5ded285ad.png" width="30%" ></a>

##### Step 2 (method 1 - quick)
Quick solution would be simply to use the node "Quick View.0". Select the data of interest and hit the "View Plot" button. That's all! For more details see node's [documentation][quick_view_documentation].

<a href="https://cloud.githubusercontent.com/assets/14345411/12719467/67722e5c-c8f5-11e5-80a5-a8f525b6dc7c.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719467/67722e5c-c8f5-11e5-80a5-a8f525b6dc7c.png" width="30%" ></a>

##### Step 2 (method 2)
Add three nodes of type ***makeTimeseriesCurve*** to the canvas and connect them with node "readXLS.0" to pass data. Note that three new nodes are highlighted with red border, indicating that there is an error (within the highlighted node).

<a href="https://cloud.githubusercontent.com/assets/14345411/12719465/676fb7bc-c8f5-11e5-872b-87eec02727e9.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719465/676fb7bc-c8f5-11e5-872b-87eec02727e9.png" width="30%" ></a>

##### Step 3 (only in method 2)
Now select the node "makeTimeseries.0" and select proper columns of loaded data in its controls. Select "Well_1" for *Y:signal* parameter and "Datetime" for *X:datetime*. Then click on the *color* to select the desired pallete. You may optionally rename the node name to "well1".

Repeat this step to nodes "makeTimeseries.1" and "makeTimeseries.2", selecting "Well_2" and "River" respectively (see screenshots).

<a href="https://cloud.githubusercontent.com/assets/14345411/12719464/676f231a-c8f5-11e5-9453-e4486868630c.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719464/676f231a-c8f5-11e5-9453-e4486868630c.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12719469/6774667c-c8f5-11e5-81eb-e98debe7cb2b.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719469/6774667c-c8f5-11e5-81eb-e98debe7cb2b.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12719466/67700d52-c8f5-11e5-966b-4e4833dc967c.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719466/67700d52-c8f5-11e5-966b-4e4833dc967c.png" width="30%" ></a>

##### Step 4 (only in method 2)
Now add the node ***TimeseriesPlot*** that is responsible for visualization.

<a href="https://cloud.githubusercontent.com/assets/14345411/12719470/6787a624-c8f5-11e5-840b-6cd2eb6179b3.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719470/6787a624-c8f5-11e5-840b-6cd2eb6179b3.png" width="30%" ></a>

##### Step 5 (only in method 2)
Connect node "TimeseriesPlot.0" with the terminals "Curve" of nodes "well1", "well2", "river". This will add graphical curves to the plotting environment. Now click "Plot" button in the node controls.

<a href="https://cloud.githubusercontent.com/assets/14345411/12719471/678b5d0a-c8f5-11e5-86d7-67ef748b6307.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719471/678b5d0a-c8f5-11e5-86d7-67ef748b6307.png" width="30%" ></a>

##### Step 6 (only in method 2)
A new window has appeared, with two subplots. Both of them share same data. The upper subplot shows data that is located within the range-window of the bottom subplot (two dragable vertical yellow lines, space between them is filled with blue). This is a convinient tool for zooming so some specific region (on the top subplot) without loosing the overview (on the bottom subplot).

This plotting window has many features available with right-mouse-click. Additionally two features are available from the node controls-menu (*Data Points* - display data-points; *Cross-hair* - toggle cross-hair)
- **navigate**: hold left-mouse-button and drag
- **navigate**: drag left and right the region-select box (on the bottom subplot)
- **zoom**: mouse-wheel
- **scale**: hold right-mouse-button and drag
- **grid**: available from context menu

<a href="https://cloud.githubusercontent.com/assets/14345411/12719472/678cc9a6-c8f5-11e5-9790-259edb1657c2.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12719472/678cc9a6-c8f5-11e5-9790-259edb1657c2.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[quick_view_documentation]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Quick-View>