# Node: Make Curve
Generate a timeseries curve from table for plotting with [Plot Curves][url:plot_curves] node.

---

### Basic Usage
1. Pass a table to node's terminal `df`.
2. Select column with data values in `Y:signal` (these values will be considered as y-axis values)
3. Select column with datetime in `X:datetime` (these datetimes will be considered as x-axis values)
4. Customize graphic options of the curve (Line options/Scatter options)
5. Pass timeseries curve from terminal `Curve` to node [Plot Curves][url:plot_curves]

### Background
Node receives a pandas.DataFrame and generates a [pyqtgraph.PlotDataItem][url:plotdataitem] with y-value -- values from column `Y:signal` and x-value -- values from column `X:datetime` converted into [unix time][url:epoch]. An UTC offset is added to datetime. This PlotDataItem is then placed into `Curve` terminal. 

Additionally this node generates a DataFrame with one data-column where indexes are datetimes. This DataFrame can be quickly plotted with [PythonEval][url:eval] node using dataframe's method [.plot()][url:plot]

### Input terminals
- ***df:*** *\<pandas.DataFrame\>*

### Output terminals
- ***Curve:*** *\<pyqtgraph.PlotDataItem\>*
- ***pd.Series:*** *\<pandas.DataFrame\>*



### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Y:signal*             | Combobox          |   Select column name for y-axis data                                                                                                                                                                                                                                                                                                              |
| *X:datetime*             | Combobox          |   Select column name for x-axis data (must be datetime)                                                                                                                                                                                                                                                                                                                  |
| *tz correct*             | Spinbox          |   Add time-shift to timeseries (may be useful when data from different time zones is used)                                                                                                                                                                                                                                                                                                              |
| *color*             | Color selection button   |  Select color of the curve                                                                                                                                                                                                                                                                                                                  |
| *Display Line*             | Checkbox          |  Toggle visualization of the line between data-points                                                                                                                                                                                                                                                                                                               |
| *Style*             | Combobox          |  Linestyle.                                                                                                                                                                                                                                                                                                                  |
| *Linewidth*             | Spinbox          |  Linewidth.                                                                                                                                                                                                                                                                                                                  |
| *Display Data Points*             | Checkbox          |  Toggle visualization of data-points.                                                                                                                                                                                                                                                                                                                  |
| *Symbol*             | Combobox          |  Symbol that represents data-points.                                                                                                                                                                                                                                                                                                                  |
| *Size*             | Spinbox          |  Size of the symbol                                                                                                                                                                                                                                                                                                                 |




[url:plot_curves]: <https://github.com/cdd1969/pygwa/wiki/Node:-Plot-Curves>
[url:plotdataitem]: <http://www.pyqtgraph.org/documentation/graphicsItems/plotdataitem.html>
[url:epoch]: <https://en.wikipedia.org/wiki/Unix_time>
[url:eval]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-PythonEval>
[url:plot]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.plot.html>