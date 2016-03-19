# Node: Plot Overhead
Plot river stage against well stage (1) or river stage against overhead in a well (2):

1. *River water level* vs *Well groundwater level*.
2. *River water level* vs (*Well groundwater level* minus *River water level*).

---

### Basic Usage
1. Pass table into node's terminal `In`.
2. Select column name with river water level data in the ui-parameter `X: River WL`
3. Select column name with well groundwater level data in the ui-parameter `Y: Well GWL`
4. *Optional.* Select trendline mode in `trendline`
5. *Optional.* Fill hydrological values of interest in `Hydrological Values`
6. *Optional.* Specify plot graphical parameter in `Plot Parameters`
7. Hit `Plot` button. A window with scatter plot pops up.

### Background
...

### Input terminals
- ***In:*** *\<pandas.DataFrame\>*

### Output terminals
- ***(no output)***



### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *X: River WL*             | Combobox          |   Select column name with data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *X: River WL*             | Combobox          |   Select column name with data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *X: River WL*             | Combobox          |   Select column name with data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *X: River WL*             | Combobox          |   Select column name with data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *X: River WL*             | Combobox          |   Select column name with data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *Signal Units*             | Lineedit          |   Specify units of the selected data (units will be displayed on the histogram plot)                                                                                                                                                                                                                                                                                                                  |
| *Histogram Type*             | Combobox          |   Select histogram type <ul><li>Frequency - histogram values represent number of data-points within bins</li><li>Relative Frequency - histogram values represent ration of data-points within bins to the total number of data-points</li><li>Normalized - histogram values represent the probability density function at the bin, normalized such that the integral over the range is 1</li></ul>|                                                                                                                                                                                                                                                                                                             |
| *Bins*             | Spinbox          |   Select number of bins                                                                                                                                                                                                                                                                                                                  |
| *Data Max*             | Read only          |   Maximum value of the selected data                                                                                                                                                                                                                                                                                                                  |
| *Data Min*             | Read only          |   Minimum value of the selected data                                                                                                                                                                                                                                                                                                                  |
| *Bin Width*             | Read only          |   Calculated bin width as (`Data Max` - `Data Min`)/`Bins`                                                                                                                                                                                                                                                                                                                  |
| *Plot*             | Pushbutton          |  Hit this button to generate histogram plot                                                                                                                                                                                                                                                                                                                  |



[url:make_curve]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Make-Curve>
[url:graphics_widget]: <http://www.pyqtgraph.org/documentation/widgets/graphicslayoutwidget.html>
[url:dist]: <https://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.distplot.html>