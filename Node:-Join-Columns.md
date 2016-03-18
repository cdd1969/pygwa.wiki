# Node: Join Columns
Node is able to join columns from table `B` to table `A`

---

### Basic Usage
1. Pass into terminal `A` a table that will be appended.
1. Pass into terminal `B` a table from which columns will be appended (make sure tables have equal length).
3. **Add column**: click on the `Add` button in node's UI and select desired column name of table `B` (number of joined columns is not limited)
4. **Remove added column**: click with Right-Mouse-Button on the joined column label, and select `Remove` in the context menu.
4. Result is stored in output terminal `Out`


### Background
...

### Input terminals
- ***A:*** *\<pandas.DataFrame\>*
- ***B:*** *\<pandas.DataFrame\>*

### Output terminals
- ***Out:*** *\<pandas.DataFrame\>*

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Add*             | Combobox          |  Select the name of the column from table `B` that will be added to `A`. Note, that added columns can be removed (RMB>Remove)                                                                                                                                                                                                                                                                                                                   |