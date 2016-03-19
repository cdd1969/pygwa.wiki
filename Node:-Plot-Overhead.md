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
| *X: River WL*             | Combobox          |   Select column name with river water level data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *Y: Well GWL*             | Combobox          |   Select column name with well groundwater level data from table in `In`                                                                                                                                                                                                                                                                                                       |
| *plot overheads*             | Checkbox          |   Toggle plotting of *overhead* instead of well GWL on y-axis                                                                                                                                                                                                                                                                                                       |
| *trendline*             | Combobox          |   Select trendline   <ul><li>None -- no trendline</li><li>Normal -- trendline</li><li>Shifted -- trendline shifted to the most distant point above the original</li></ul>                                                                                                                                                                                                                                                                                                    |
| *Hydrological Values*             | Checkbox          |   Toggle annotation for hydrological values. This option works only when trendline has been selected.<ul><li>MHW -- Mean High Water</li><li>MLW -- Mean Low Water</li><li>MLWS -- Mean Low Water Springs</li><li>LLW -- Lowest Low Water</li></ul>                                                                                                                                                                                                                                                                                                          |
| ***Plot Parameters***             |           |                                                                                                                                                                                                                                                                                                          |
| *title*             | Lineedit          |   Title of the plot                                                                                                                                                                                                                                                                                                       |
| *title_fontsize*             | Spinbox          |   Title fontsize                                                                                                                                                                                                                                                                                                       |
| *xlabel*             | Lineedit          |   Label of the x-axis                                                                                                                                                                                                                                                                                                       |
| *ylabel*             | Lineedit          |   Label of the y-axis                                                                                                                                                                                                                                                                                                       |
| *axeslabel_fontsize*             | Spinbox          |   Fontsize of the axis labels                                                                                                                                                                                                                                                                                                       |
| *legendlabels*             | Lineedit          |   Custom legend labels for objects. If `[None]` -- default ames are used. To specify your own legend labels give `['myDotsName']` for a case without trendline and `['myDotsName', 'myTrendlineName']` for a case with trendline                                                                                                                                                                                                                                                                                                     |
| *legend_fontsize*             | Spinbox          |   Fontsize of the legend labels                                                                                                                                                                                                                                                                                                      |
| *annotation_fontsize*             | Spinbox          |   Fontsize of the annotations (hydr. values)                                                                                                                                                                                                                                                                                                     |
| *marker*             | Combobox          |   Marker to draw points                                                                                                                                                                                                                                                                                                       |
| *marker size*             | Spinbox          |   Marker size                                                                                                                                                                                                                                                                                                       |
| *xlim*             | Lineedit          |   Set specific limits of the x-axis (e.g. `[-1., 1.]`)                                                                                                                                                                                                                                                                                                      |
| *ylim*             | Lineedit          |   Set specific limits of the y-axis (e.g. `[-5., 0.5]`)                                                                                                                                                                                                                                                                                                        |
| *Plot*             | Pushbutton          |  Hit this button to generate scatter plot                                                                                                                                                                                                                                                                                                                  |



[url:make_curve]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Make-Curve>
[url:graphics_widget]: <http://www.pyqtgraph.org/documentation/widgets/graphicslayoutwidget.html>
[url:dist]: <https://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.distplot.html>