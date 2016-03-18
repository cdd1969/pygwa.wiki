# Node: Divide
Node is able to divide each row in a column by an arbitrary constant value, or divide values in column#1 by values in column#2 row-wise.

---

### Basic Usage
1. Pass into terminal `A` a table that has a column which has to divided.
2. Select in UI parameter `a` the name of the column which has to be divided.
2. If a constant value will be used for division
  * Set desired constant in UI parameter `c`
3. If row-wise division of two columns
  * Pass into terminal `B` a table.
  * Select in UI parameter `b` the name of the column.
4. Result is stored in output terminal `Out`


### Background
A pandas.DataFrame in `A` is copied with [pandas.DataFrame.copy(deep=False)][url:copy] method. Afterwards a division is performed with newly copied data using column from DataFrame in `B` or a constant value `c`.

### Input terminals
- ***A:*** *\<pandas.DataFrame\>*
- ***B:*** *\<pandas.DataFrame\>*

### Output terminals
- ***Out:*** *\<pandas.DataFrame\>*

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *a*             | Combobox          |  Select the name of the column from table in `A` which will be divided                                                                                                                                                                                                                                                                                                                   |
| *b*                  | Combobox            |  Select the name of the column from table in `B` which will used for division of `a`                                                                                                                                                                                                                                                                                                                                          |
| *c*             | Spinbox            |  A constant value that will be used for division of `a`                                                                                                            |



[url:copy]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.copy.html#pandas.DataFrame.copy>