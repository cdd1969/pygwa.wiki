# Node: Quick View
This node is the main tool that is used to display data-tables (as spreadsheet or as line-plots of column data). This node can also be used to quickly export a table-selection or the whole table. 

---

### Basic Usage
1. Find the table you want to export in any output terminal of any node.
2. Pass table into node's terminal *In*.
3. A list of column labels will appear at nodes UI. You may toggle columns that you would like to visualize by clicking on checkbox next to column labels.

4. **View data-table as spreadsheet**
  * Click on *View Table* button.
  * A window pops up.

5. **View data-table as line-plots.**
  * Click on *View Plot*.
  * [Check/Uncheck] the column name with datetime if you [want/do not want] to plot with datetime as x-axis. If unchecked - x-axis is considered to be row indexes of the table.
  * A window pops up where selected columns with numerical data are plotted.

6. **Copy arbitrary selection from table to clipboard**
  * Open table-view (step 4).
  * Select cells of interest.
  * Toggle context menu with Right-Mouse-Button.
  * Click on *Copy Selection* (alternatively press <kbd>Ctrl</kbd>+<kbd>c</kbd>).
  * Now cells are copied into buffer and can be pasted into Excel or Text-editor with <kbd>Ctrl</kbd>+<kbd>v</kbd>.

7. **Export whole table to CSV file**
  * Open table-view (step 4).
  * Toggle context menu with Right-Mouse-Button.
  * Click on *Save all*.


### Background
Table-View is a QTableView with a QAbstractTableModel generated out of pandas DataFrame in terminal *In*. Plot - is a matplotlib figure, in which all numerical data-columns are plotted with [pandas.DataFrame.plot()][url:plot] method with default arguments.

### Input terminals
- ***In:*** *\<pandas.DataFrame\> object*

### Output terminals
- ***(no output)***



### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|
| *column label*             | Checkbox + String          |   Whenever a valid input reaches node's terminal *In*, a list with columns labels is generated in the node's UI. Checkbox allows to (de-)select desired columns. After checkbox follows string with formatted as `"COLUMN_LABEL ;; dtype <COLUMN_DATA_TYPE>"` where *COLUMN_LABEL* is a string with column label (header) and *COLUMN_DATA_TYPE* is datatype of the data stored in column (e.g. *int*, *float64*, *bool*, *unicode*, *datetime64[ns]*). **NOTE:** a common pitfall will include loading data with wrong data-type , e.g. *string* instead of *datetime*/*float*                                                                                                                                                                                                                                                                                                               |
| *View Table*             | Pushbutton          |   Hit this button to open new window and display data-table as spreadsheet.                                                                                                                                                                                                                                                                                                                  |
| *View Plot*             | Pushbutton          |  Hit this button to generate line-plot of selected columns.                                                                                                                                                                                                                                                                                                                  |




[url:plot]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.plot.html>