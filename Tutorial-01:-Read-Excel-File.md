# Tutorial 01: Read Excel File

One of the most convinient ways so store timeseries data is to use spreadsheets. This tutorial explains how to load information from an MS Excel/OpenOffice spreadsheet into **PyGWA** for further processing.

***


##### Step 1
Create a new flowchart (Menu -> Flowchart -> New).

<a href="https://cloud.githubusercontent.com/assets/14345411/12705885/2849658c-c879-11e5-93f4-53c3d82c6aa0.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705885/2849658c-c879-11e5-93f4-53c3d82c6aa0.png" width="30%" ></a>

##### Step 2
Find the Node ***Read XLS*** in the Node Library.

<a href="https://cloud.githubusercontent.com/assets/14345411/12705884/2848d324-c879-11e5-8f73-55081bd704f6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705884/2848d324-c879-11e5-8f73-55081bd704f6.png" width="30%" ></a>

##### Step 3
Now place a Node ***Read XLS*** to the flowchart canvas by drag'n'dropping the node's name into the black area. A graphical representation of the Node should appear on the canvas (you can adjust zoom level by scrolling the mouse wheel). A nNew Node has is called "Read XLS.0". Note that the dock-widget *Node Controls* now shows the name of the selected node (newly created nodes are automatically selected) and UI-controls of the "Read XLS.0".

<a href="https://cloud.githubusercontent.com/assets/14345411/12705886/284bb698-c879-11e5-9294-cc2bea479ae0.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705886/284bb698-c879-11e5-9294-cc2bea479ae0.png" width="30%" ></a>

##### Step 4
Now, in order to select a *.xls* data-file, press the button "Select File" in the *Node Controls* dock-widget. A pop-up selection window appears. Select there the test data-file (abailable [here][testdata]) and click "Open".

<a href="https://cloud.githubusercontent.com/assets/14345411/12705887/284c78da-c879-11e5-8871-7f5aac4142e9.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705887/284c78da-c879-11e5-8871-7f5aac4142e9.png" width="30%" ></a>

##### Step 5
Now the file is selected by not yet loaded! You may adjust some loading parameters in UI-controls (see [Read XLS Node Help][readXLShelp] for the parameters' description). Finally click "Load File" button in the Node UI-controls. This will run the script behind the scenes and inform user about the loading status. Select the node "Read XLS.0" by clicking it on the canvas (the selected node is highlighted) and inspect the dock-widget *Selected Node*. The loaded data is placed in the output terminal "output" of the "Read XLS.0" node. At this step the data is loaded. You may want to check what exactly has been loaded. To do so, proceed to the steps 6-8.

<a href="https://cloud.githubusercontent.com/assets/14345411/12705888/28678e90-c879-11e5-9905-68a0e6272705.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705888/28678e90-c879-11e5-9905-68a0e6272705.png" width="30%" ></a>

##### Step 6
To visualize the loaded data add node ***Quick View*** the same way as described in steps 2,3. The node "Quick View.0" appears.

<a href="https://cloud.githubusercontent.com/assets/14345411/12705891/2868c99a-c879-11e5-8ef9-e87a677339a1.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705891/2868c99a-c879-11e5-8ef9-e87a677339a1.png" width="30%" ></a>

##### Step 7
In order to pass the data from node "Read XLS.0" to node "Quick View.0" connect output terminal "output" of "Read XLS.0" with input terminal "in" of "Quick View.0" by dragging the line between them. Both terminals are colored with green indicating, that data was transmitted without errors.

<a href="https://cloud.githubusercontent.com/assets/14345411/12705889/2867ebe2-c879-11e5-8fb2-8e02923715f2.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705889/2867ebe2-c879-11e5-8fb2-8e02923715f2.png" width="30%" ></a>

##### Step 8
Select the node "Quick View.0" and click two buttons "View Table", "View Plot" located in the UI-controls dock-widget. Two windows appear.

**NOTE:** you may select and copy data from the ***Quick View: Table View*** and then paste it into EXCEL or text-file! To do so, select cells and press Ctrl+C or open context menu by pressing right mouse button. Then you may paste your data by pressing Ctrl+V.

<a href="https://cloud.githubusercontent.com/assets/14345411/12705890/28682206-c879-11e5-9631-4d6f6db24495.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12705890/28682206-c879-11e5-9631-4d6f6db24495.png" width="30%" ></a>


[readXLShelp]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Read-XLS>
[testdata]: <https://github.com/cdd1969/pygwa/blob/master/examples/data/test_data.xlsx>