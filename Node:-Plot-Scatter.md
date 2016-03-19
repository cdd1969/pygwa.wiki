# Node: Plot Scatter
Display a scatter plot of specific columns in the passed table.

---

### Basic Usage
1. Pass table into node's terminal `In`.
2. A list of column labels appears at nodes UI below `Plot` button. You may change units there.
3. Click on button `Plot`. A window pops up. There select one or two columns (select second column with <kbd>Ctrl</kbd>+<kbd>LMB</kbd>) for plotting.

### Background
Node uses default [ScatterPlotWidget][url:spw] from pyqtgraph, improved for accepting pandas.DataFrame objects. Here is the default description:
> Given a record array, display a scatter plot of a specific set of data. This widget includes controls for selecting the columns to plot, filtering data, and determining symbol color and shape. This widget allows the user to explore relationships between columns in a record array.

> The widget consists of four components:

> 1. A list of column names from which the user may select 1 or 2 columns to plot. If one column is selected, the data for that column will be plotted in a histogram-like manner by using pseudoScatter(). If two columns are selected, then the scatter plot will be generated with x determined by the first column that was selected and y by the second.
> 2. A DataFilter that allows the user to select a subset of the data by specifying multiple selection criteria.
> 3. A ColorMap that allows the user to determine how points are colored by specifying multiple criteria.
> 4. A PlotWidget for displaying the data.


### Input terminals
- ***In:*** *\<pandas.DataFrame\> object*

### Output terminals
- ***(no output)***



### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Plot*             | Pushbutton          |  Hit this button to open ScatterPlotWidget.                                                                                                                                                                                                                                                                                                                  |
| *column label*             | Lineedits          |   Lineedits to change `name` and `units` of selected column. These options will only affect data in ScatterPlotWidget                                                                                                                                                                                                                                                                                                               |





[url:spw]: <http://www.pyqtgraph.org/documentation/widgets/scatterplotwidget.html>