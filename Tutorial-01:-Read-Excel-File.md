# Tutorial 01: Read Excel File

One of the most convinient ways so store timeseries data is to use spreadsheets. This tutorial explains how to load information from an MS Excel/OpenOffice spreadsheet into **PyGWA** for further processing.

The relevant flowchart can be found here: *[/examples/tutorials/01_Read_Excel_Files.fc](https://github.com/cdd1969/pygwa/tree/master/examples/tutorials/01_Read_Excel_Files.fc)*

***


##### Step 1
Create a new flowchart (Menu -> Flowchart -> New).

<a href="https://cloud.githubusercontent.com/assets/14345411/18740641/0b90f17c-80ab-11e6-9389-a9d98c3567a6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18740641/0b90f17c-80ab-11e6-9389-a9d98c3567a6.png" width="30%" ></a>

##### Step 2
Find the Node ***Read XLS*** in the Node Library.

##### Step 3
Now place a Node ***Read XLS*** to the flowchart canvas by drag'n'dropping the node's name into the black area. A graphical representation of the Node should appear on the canvas (you can adjust zoom level by scrolling the mouse wheel). A new node has is called "Read XLS.0". Note that the dock-widget *Node Controls* now shows the name of the selected node (newly created nodes are automatically selected) and UI-controls of the "Read XLS.0".

<a href="https://cloud.githubusercontent.com/assets/14345411/18740645/0ef91722-80ab-11e6-8b86-15e191b6a153.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18740645/0ef91722-80ab-11e6-8b86-15e191b6a153.png" width="30%" ></a>

##### Step 4
Now, in order to select a *.xls* data-file, press the button "Select File" in the *Node Controls* dock-widget. A pop-up selection window appears. Select there the test data-file (abailable [here][testdata]) and click "Open".

<a href="https://cloud.githubusercontent.com/assets/14345411/18740649/13d83c00-80ab-11e6-8db9-2923c154d495.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18740649/13d83c00-80ab-11e6-8db9-2923c154d495.png" width="30%" ></a>

##### Step 5
Now the file is selected by not yet loaded! You may adjust some loading parameters in UI-controls (see [Read XLS Node Help][readXLShelp] for the parameters' description). Finally click "Load File" button in the Node UI-controls. This will run the script behind the scenes and inform user about the loading status. Select the node "Read XLS.0" by clicking it on the canvas (the selected node is highlighted) and inspect the dock-widget *Selected Node*. The loaded data is placed in the output terminal "output" of the "Read XLS.0" node. At this step the data is loaded. You may want to check what exactly has been loaded. To do so, proceed to the steps 6-8.

<a href="https://cloud.githubusercontent.com/assets/14345411/18740655/18b49a02-80ab-11e6-94c5-3ee316dcbe69.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18740655/18b49a02-80ab-11e6-94c5-3ee316dcbe69.png" width="30%" ></a>

##### Step 6
To visualize the loaded data add node ***Quick View*** the same way as described in steps 2,3. The node "Quick View.0" appears.

<a href="https://cloud.githubusercontent.com/assets/14345411/18740657/1e3cded0-80ab-11e6-8745-eddeb94a2626.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18740657/1e3cded0-80ab-11e6-8745-eddeb94a2626.png" width="30%" ></a>

##### Step 7
In order to pass the data from node "Read XLS.0" to node "Quick View.0" connect output terminal "output" of "Read XLS.0" with input terminal "in" of "Quick View.0" by dragging the line between them. Both terminals are colored with green indicating, that data was transmitted without errors.

<a href="https://cloud.githubusercontent.com/assets/14345411/18740660/22be764e-80ab-11e6-913a-09b70d479883.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18740660/22be764e-80ab-11e6-913a-09b70d479883.png" width="30%" ></a>

##### Step 8
Select the node "Quick View.0" and click two buttons "View Table", "View Plot" located in the UI-controls dock-widget. Two windows appear.

**NOTE:** you may select and copy data from the ***Quick View: Table View*** and then paste it into EXCEL or text-file! To do so, select cells and press Ctrl+C or open context menu by pressing right mouse button. Then you may paste your data by pressing Ctrl+V.

<a href="https://cloud.githubusercontent.com/assets/14345411/18741562/2f8a1c02-80b0-11e6-9a69-be881fb4572a.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18741562/2f8a1c02-80b0-11e6-9a69-be881fb4572a.png" width="30%" ></a>


[readXLShelp]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Read-XLS>
[testdata]: <https://github.com/cdd1969/pygwa/blob/master/examples/data/test_data.xlsx>