# Tutorial 02: Plot Timeseries

It is always good to inspect the timeseries data visually for its plausibility. Sometimes the measuring device fails causing NaN values or an instantaneous water-level change. Moreover it may be useful to compare timeseries by plotting them together (e.g . see the dumping effect of the aquifer for wells located further away from the shore line). In this tutorial we will load groundwater head timeseries data of three observation wells and plot them on a single canvas. It is shown how to make the plotting in two different ways (method 1 and 2). Method 1 is really quick and convenient, however lacks some features that are included in method 2.

The relevant flowchart can be found here: *[/examples/tutorials/02_Plot_Timeseries.fc](https://github.com/cdd1969/pygwa/tree/master/examples/tutorials/02_Plot_Timeseries.fc)*
***

##### Step 1
Load the test data as described in the **[first tutorial][tutorial01]**.

<a href="https://cloud.githubusercontent.com/assets/14345411/18742680/e560d782-80b5-11e6-9103-4d3e9c43f2b4.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742680/e560d782-80b5-11e6-9103-4d3e9c43f2b4.png" width="30%" ></a>

##### Step 2 (method 1 - quick)
A quick solution would be simply to use the node "Quick View.0". Select the data of interest and hit the "View Plot" button. That's all! For more details see node's [documentation][quick_view_documentation].

<a href="https://cloud.githubusercontent.com/assets/14345411/18742686/ebfc9630-80b5-11e6-9615-7e543ae84f6a.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742686/ebfc9630-80b5-11e6-9615-7e543ae84f6a.png" width="30%" ></a>

##### Step 2 (method 2)
Alternatively, add three ***Make Curve*** nodes to the canvas and connect them with node "Read XLS.0" to pass the data.

<a href="https://cloud.githubusercontent.com/assets/14345411/18742690/ef4b4534-80b5-11e6-882d-85f08f12021f.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742690/ef4b4534-80b5-11e6-882d-85f08f12021f.png" width="30%" ></a>

##### Step 3 (only in method 2)
Rename the nodes (double clicking on the node name) to "well", "river". Now click on the "well" node and select proper columns of loaded data in its controls. Select "GW_1" for *Y:signal* parameter and "Datetime" for *X:datetime*. Then click on the *color* to select the desired pallet.

Repeat this step with the "river" ("Make Curve") node, selecting the "River" column in the *Y:signal* parameter.

<a href="https://cloud.githubusercontent.com/assets/14345411/18742697/f5b28d42-80b5-11e6-8248-9d7f68862bac.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742697/f5b28d42-80b5-11e6-8248-9d7f68862bac.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/18742695/f266027c-80b5-11e6-897a-c515d08a095d.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742695/f266027c-80b5-11e6-897a-c515d08a095d.png" width="30%" ></a>


##### Step 4 (only in method 2)
Now add a node ***Plot Curves*** that is responsible for visualization. Connect it to terminals "Curve" of nodes "well" and "river". This will add graphical curves to the plotting environment. Now click the "Plot" button in the Node Controls.

<a href="https://cloud.githubusercontent.com/assets/14345411/18742702/f8f4f5da-80b5-11e6-8b8e-19a38cf823cb.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742702/f8f4f5da-80b5-11e6-8b8e-19a38cf823cb.png" width="30%" ></a>

##### Step 5 (only in method 2)
A new window with two subplots appears. Both of them share same data. The upper subplot shows a slice of the data that is located within the range-window of the bottom subplot (two dragable vertical yellow lines, space between them is filled with blue). This is a convenient tool for taking a closer look into some specific moment in time without loosing a data-overview.

This plotting window has many features that are available with right-mouse-click. Additionally two features are available from the node controls-menu (*Data Points* - display data-points; *Cross-hair* - toggle cross-hair)
- **navigate**: drag with <kbd>LMB</kbd>
- **navigate**: drag left and right the region-select box (on the bottom subplot)
- **zoom**: mouse-wheel
- **scale**: drag with <kbd>RMB</kbd>
- **grid**: available from context menu (<kbd>RMB</kbd> click)

<a href="https://cloud.githubusercontent.com/assets/14345411/18742707/fcb9fabc-80b5-11e6-9423-d5287f2a7fcc.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18742707/fcb9fabc-80b5-11e6-9423-d5287f2a7fcc.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[quick_view_documentation]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Quick-View>