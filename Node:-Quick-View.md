# Node: Quick View
This node is the main tool that is used to display data-tables (as spreadsheet or as line-plots of column data). This node can also be used to quickly export a table-selection or the whole table. 

---

### Basic Usage
1. Find the table you want to export in any output terminal of any node.
2. Pass table into node's terminal `In`
3. A list of column labels will appear at nodes UI. You may toggle columns that you would like to visualize by clicking on checkbox next to column labels.

4. **View data-table as spreadsheet**
  * Click on *View Table* button
  * A window pops up
5. **View data-table as line-plots.**
  * Click on *View Plot*
  * A window pops up where selected columns with numerical data are plotted against row index (y-axis -- data, x-axis -- row index)
6. **Copy arbitrary selection from table to clipboard**
  * Open table-view (step 4)
  * Select cells of interest
  * Toggle context menu with Right-Mouse-Button
  * Click on *Copy Selection* (alternatively press <kbd>Ctrl</kbd>+<kbd>c</kbd>)
  * Now cells are copied into buffer and can be pasted into Excel or Text-editor with <kbd>Ctrl</kbd>+<kbd>v</kbd>

7. **Export whole table to CSV file**
  * Open table-view (step 4)
  * Toggle context menu with Right-Mouse-Button
  * Click on *Save all*


### Background
Table-View is a QTableView with a QAbstractTableModel generated out of pandas DataFrame in terminal *In*. Plot - is a matplotlib figure, in which all numerical data-columns are plotted with [pandas.DataFrame.plot()][url:plot] method with default arguments.

### Input terminals
***In:*** *\<pandas.DataFrame\> object*

### Output terminals
***output:*** *\<pandas.DataFrame\> object*
***(no output)***

[url:plot]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.plot.html>