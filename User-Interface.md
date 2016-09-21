<a href="https://cloud.githubusercontent.com/assets/14345411/12919288/b1fe6342-cf43-11e5-899b-b926e1c1f5e5.png"><img align="right" src="https://cloud.githubusercontent.com/assets/14345411/12919288/b1fe6342-cf43-11e5-899b-b926e1c1f5e5.png" width="60%" ></a>
The GUI of PyGWA consist of 6 main parts:


1. [Main Menu and the Toolbar](#i)
2. [Flowchart Canvas](#ii)
3. [Node Library](#iii)
4. [Selected Node Controls](#iv)
5. [Hover Info](#v)
6. [Selected Node Info](#vi)

## 1. Main Menu and the Toolbar <a name="i"></a>

The menu provides a set of basic functions that allow user to save and restore flowcharts, copy and paste selected nodes.

## 2. Flowchart Canvas <a name="ii"></a>

This is the area where the flowchart is built.

The flowchart canvas can 
- **Pan** - pan with <kbd>LMB</kbd>
- **Zoom** - use mouse wheel
- **Add node** - drag'n'drop node to the canvas area from the [node library](#iii)
- **Move node** - drag the node with <kbd>LMB</kbd>
- **Connect nodes** - simply draw a line with <kbd>LMB</kbd> between input and output terminals of two different nodes
- **Select node/connection** - click on it with <kbd>LMB</kbd>. Selected node/connection is highlighted.
- **Remove node/connection** - select a node/connection and press <kbd>Del</kbd>

## 3. Node Library <a name="iii"></a>

Node Library shows all registered node types that the user may use. These nodes can be drag'n'dropped from here into the flowchart canvas.

<img src="https://cloud.githubusercontent.com/assets/14345411/12922514/19a5a6dc-cf52-11e5-8f5a-93540c3acb4e.png" width="25%">


## 4. Selected Node Controls <a name="iv"></a>

This dock-widget shows controls (node User Interface(UI)/node Control Unit/node Controls) of a selected node. Most nodes do have controls. These controls can **(1)** either represent parameters that will be passed to the node back-end processing script (these params are usually checkbox, text-field, combobox, spinbox etc.) or **(2)** trigger action (push-buttons).

Below two examples of different node's UI are shown.

<img src="https://cloud.githubusercontent.com/assets/14345411/12922648/a82a4bc4-cf52-11e5-96da-e18d7189026a.png" width="25%">
<img src="https://cloud.githubusercontent.com/assets/14345411/12922649/a8437a22-cf52-11e5-9bc3-70c428a35817.png" width="25%">

## 5. Hover Info <a name="v"></a>

This dock-widget shows information about the data that is located in the hoovered terminal.

## 6. Selected Node Info <a name="vi"></a>

This dock-widget shows:
- a short description of the selected node.
- data that is stored in node's terminal(-s)
- (**!!!**) exceptions and a traceback if an error occur during the processing. This is an extremely useful feature to understand what has gone wrong.