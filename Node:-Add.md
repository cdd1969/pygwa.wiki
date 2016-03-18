# Node: Add
Node is able to add an arbitrary constant value to a whole column, or sum two columns row-wise.

---

### Basic Usage
1. Pass into terminal `A` a table that has a column to which a value has to be added.
2. Select in UI parameter `a` the name of the column to which a value has to be added.
2. If a constant has to be added to all rows in the selected column
  * Set desired constant in UI parameter `c`
3. If another columns has to be added to the selected column
  * Pass into terminal `B` a table that has a column which will be added.
  * Select in UI parameter `b` the name of the column which will be added.
4. Result is stored in output terminal `Out`


### Background
A pandas.DataFrame in `A` is copied with [pandas.DataFrame.copy(deep=False)][url:copy] method. Afterwards a column from DataFrame in `B` or a constant value is added.

### Input terminals
- ***A:*** *\<pandas.DataFrame\>*
- ***B:*** *\<pandas.DataFrame\>*

### Output terminals
- ***Out:*** *\<pandas.DataFrame\>*

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *a*             | Combobox          |  Select the name of the column from table in `A` to which data will be added                                                                                                                                                                                                                                                                                                                   |
| *b*                  | Combobox            |  Select the name of the column from table in `B` which will be added to column given in `a`.                                                                                                                                                                                                                                                                                                                                          |
| *c*             | Spinbox            |  A constant value that will be added to every row in selected column in `a`.                                                                                                            |



[url:copy]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.copy.html#pandas.DataFrame.copy>