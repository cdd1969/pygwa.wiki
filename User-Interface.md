<a href="https://cloud.githubusercontent.com/assets/14345411/12919288/b1fe6342-cf43-11e5-899b-b926e1c1f5e5.png"><img align="right" src="https://cloud.githubusercontent.com/assets/14345411/12919288/b1fe6342-cf43-11e5-899b-b926e1c1f5e5.png" width="50%" ></a>
The GUI of PyGWA consist of 6 main parts:


1. [Main Menu and the Toolbar](#i)
2. [Flowchart Canvas](#ii)
3. [Node Library](#iii)
4. [Selected Node Controls](#iv)
5. [Hover Info](#v)
6. [Selected Node Info](#vi)

## 1. Main Menu and the Toolbar <a name="i"></a>

Main Menu contains following positions:

* Menu
 * Flowchart
    * New
    * Save (<kbd>Ctrl</kbd>+<kbd>s</kbd>)
    * Save As (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>s</kbd>)
    * Load (<kbd>Ctrl</kbd>+<kbd>O</kbd>)
 * Library
    * Add new Node
 * Quit (<kbd>Alt</kbd>+<kbd>F4</kbd>)
* Help
  * Documentation
  * About

The submenu *Menu > Flowchart* allows user to save and restore flowcharts. Flowcharts are saved into ASCII files  with *.fc* extension.

The submenu *Menu > Library* gives controls over the existing node library. In future it is planned to add feature to upload custom-nodes directly via this menu. Currently not implemented.

## 2. Flowchart Canvas <a name="ii"></a>

This is the area where the nodes are placed and the connections between them are initialized.

- **Pan** - pan with LMB
- **Zoom** - use mouse wheel
- **Add node** - drag'n'drop node to the canvas area from the [node library](#iii)
- **Move node** - drag the node with LMB
- **Connect nodes** - simply draw a line between input and output terminals of two different nodes
- **Select node/connection** - click on it
- **Remove node/connection** - select the node/connection and press <kbd>Del</kbd>

## 3. Node Library <a name="iii"></a>

Node Library shows all registered node types in a treewidget. The search field above it can be used fo quick search. Note, that the Node Library is a dock-widget and therefore may be moved.

<img src="https://cloud.githubusercontent.com/assets/14345411/12922514/19a5a6dc-cf52-11e5-8f5a-93540c3acb4e.png" width="25%">


## 4. Selected Node Controls <a name="iv"></a>

This dock-widget shows controls (node User Interface(UI)/node Control Unit) of the selected node. Most nodes do have controls (e.g. node *Pipe* doesn't). These controls can **(1)** either represent parameters that will be passed to the node back-end processing script (these params are usually checkbox, text-field, combobox, spinbox etc.) or **(2)** trigger action (push-buttons). Sometimes, the change of the parameter will propagate execution of the back-end script as well (e.g. node *makeTimeseriesCurve*).

Below two examples of different node's UI are shown.

<img src="https://cloud.githubusercontent.com/assets/14345411/12922648/a82a4bc4-cf52-11e5-96da-e18d7189026a.png" width="25%">
<img src="https://cloud.githubusercontent.com/assets/14345411/12922649/a8437a22-cf52-11e5-9bc3-70c428a35817.png" width="25%">

## 5. Hover Info <a name="v"></a>

This dock-widget shows information about the data that is located in the hoovered terminal.

## 6. Selected Node Info <a name="vi"></a>

This dock-widget shows:
- a short description of the selected node.
- data that is stored in node's terminal(-s)
- (**!!!**) exceptions and a traceback if any error occur during processing. This is extremely useful to understand what is going wrong.