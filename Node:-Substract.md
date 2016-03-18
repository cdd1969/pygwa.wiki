# Node: Subtract
Node is able to subtract an arbitrary constant value from every row in a given column, or subtract two columns row-wise.

---

### Basic Usage
1. Pass into terminal `A` a table that has a column from which a value has to be subtracted.
2. Select in UI parameter `a` the name of the column from which a value has to be subtracted.
2. If a constant has to be subtracted from every row in the selected column
  * Set desired constant in UI parameter `c`
3. If another column has to be subtracted from the selected column
  * Pass into terminal `B` a table that has a column which will be subtracted.
  * Select in UI parameter `b` the name of the column which will be subtracted.
4. Result is stored in output terminal `Out`


### Background
A pandas.DataFrame in `A` is copied with [pandas.DataFrame.copy(deep=False)][url:copy] method. Afterwards a column from DataFrame in `B` or a constant value is subtracted.

### Input terminals
- ***A:*** *\<pandas.DataFrame\>*
- ***B:*** *\<pandas.DataFrame\>*

### Output terminals
- ***Out:*** *\<pandas.DataFrame\>*

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *a*             | Combobox          |  Select the name of the column from table in `A` from which data will be subtracted                                                                                                                                                                                                                                                                                                                   |
| *b*                  | Combobox            |  Select the name of the column from table in `B` which will be subtracted from column given in `a`.                                                                                                                                                                                                                                                                                                                                          |
| *c*             | Spinbox            |  A constant value that will be subtracted from every row in selected column in `a`.                                                                                                            |



[url:copy]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.copy.html#pandas.DataFrame.copy>