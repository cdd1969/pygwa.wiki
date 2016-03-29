# Node: Plot Curves
This node is the main tool for visualization of timeseries. Timeseries curves can be generated with [Make Curve][url:make_curve] node.

---

### Basic Usage
1. Pass curves (generated with [Make Curve][url:make_curve] node) into node's terminal `Curves`.
2. Hit `Plot` button. A window with timeseries pops up.
3. Customize plot-options in context menu that is toggled by clicking <kbd>RMB</kbd> on the upper subplot canvas

### Background
A [pyqtgraph.GraphicsLayoutWidget][url:graphics_widget] is configured with custom datetime x-axis. Note, that curves have [unix time][url:epoch] integers as x-values.

### Input terminals
- ***Curves:*** *\<pyqtgraph.PlotDataItem\>* - curves that can be generated with [Make Curve][url:make_curve] node

### Output terminals
- ***(no output)***



### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Y:Label*             | Lineedit          |   Set appropriate name for y-axis label                                                                                                                                                                                                                                                                                                              |
| *Y:Units*             | Lineedit          |   Set appropriate name for y-axis units label.                                                                                                                                                                                                                                                                                                                  |
| *Crosshair*             | Checkbox          |   Toggle crosshair under mouse cursor in the plot widget.                                                                                                                                                                                                                                                                                                                  |
| *Plot*             | Pushbutton          |  Hit this button to open timeseries plot widget.                                                                                                                                                                                                                                                                                                                  |
| *other options*             | context menu          |  Discover other options available in context menu (<kbd>RMB</kbd> on the upper subplot canvas).                                                                                                                                                                                                                                                                                                                  |



[url:make_curve]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Make-Curve>
[url:graphics_widget]: <http://www.pyqtgraph.org/documentation/widgets/graphicslayoutwidget.html>
[url:epoch]: <https://en.wikipedia.org/wiki/Unix_time>