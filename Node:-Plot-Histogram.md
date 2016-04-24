# Node: Plot Histogram
Plot histogram and cumulative histogram of the passed signal. Three histogram types are available: *Frequency, Relative frequency* and *Normalized*.

---

### Basic Usage
1. Pass table into node's terminal `In`.
2. Select column name with data in the ui-parameter `Signal`
3. Type units of the data in `Signal Units`
4. Select histogram type
5. Set number of bins in `Bins` (notice how the parameter `Bin Width` changes with change of the number of bins)
6. Hit `Plot` button. A window with histograms pops up.

### Background
Function [sns.distplot()][url:dist] is used for generation of the histograms. 

### Input terminals
- ***In:*** *\<pandas.DataFrame\>*

### Output terminals
- ***(no output)***



### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Signal*             | Combobox          |   Select column name with data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *Signal Units*             | Lineedit          |   Specify units of the selected data (units will be displayed on the histogram plot)                                                                                                                                                                                                                                                                                                                  |
| *Histogram Type*             | Combobox          |   Select histogram type <ul><li>Frequency - histogram values represent number of data-points within bins</li><li>Relative Frequency - histogram values represent ration of data-points within bins to the total number of data-points</li><li>Normalized - histogram values represent the probability density function at the bin, normalized such that the integral over the range is 1</li></ul>|                                                                                                                                                                                                                                                                                                             |
| *Bins*             | Spinbox          |   Select number of bins                                                                                                                                                                                                                                                                                                                  |
| *Bin Width*             | Read only          |   Calculated bin width as (`Data Max` - `Data Min`)/`Bins`                                                                                                                                                                                                                                                                                                                  |
| *Max*             | Read only          |   Maximum value of the data in the selected column                                                                                                                                                                                                                                                                                                                  |
| *Min*             | Read only          |   Minimum value of the data in the selected column                                                                                                                                                                                                                                                                                                                  |
| *Mean*             | Read only          |   Mean value of the data in the selected column                                                                                                                                                                                                                                                                                                                  |
| *Median*             | Read only          |   Median (middle) value of the data in the selected column                                                                                                                                                                                                                                                                                                                  |
| *STD*             | Read only          |   Standard deviation of the data in the selected column                                                                                                                                                                                                                                                                                                                |
| *Plot*             | Pushbutton          |  Hit this button to generate histogram plot                                                                                                                                                                                                                                                                                                                  |



[url:make_curve]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Make-Curve>
[url:graphics_widget]: <http://www.pyqtgraph.org/documentation/widgets/graphicslayoutwidget.html>
[url:dist]: <https://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.distplot.html>