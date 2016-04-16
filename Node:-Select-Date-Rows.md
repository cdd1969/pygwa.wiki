# Node: Select Date Rows
Select rows in a table based on a given datetime from another table. Also slice the data based on passed datetime.

---

### Basic Usage
1. Pass into terminal `pattern` a table that has column with pattern datetime.
2. Select in UI parameter `datetime <pattern>` the name of the correct column with datetime objects.
3. Pass into terminal `pickFrom` a table from which rows will be picked based on pattern.
2. Select in UI parameter `datetime <pickFrom>` the name of the correct column with datetime objects.
4. Result is stored in output terminal `Out`


### Background
A dataframe is deep copied. Then the [pandas.DataFrame.isin()][url:isin] method is used.

### Input terminals
- ***pattern:*** *\<pandas.DataFrame\>*
- ***pickFrom:*** *\<pandas.DataFrame\>*

### Output terminals
- ***Out:*** *\<pandas.DataFrame\>*

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *datetime \<pattern\>*             | Combobox          |  Select the name of the datetime column from table in `pattern`. This column will be used as a pattern for selecting rows in table `pickFrom`                                                                                                                                                                                                                                                                                                                |
| *datetime \<pickFrom\>*                  | Combobox            |  Select the name of the datetime column from table in `pickFrom`. This column will be compared with pattern                                                                                                                                                                                                                                                                                                                                          |
| *slice*                  | Checkbox            |  If checked -- the data will be sliced based between datetimes given in `Start` and `End`.                                                                                                                                                                                                                                                                                                                                          |
| *Start*                  | Lineedit            |  Datetime in format _YYYY-MM-DD HH:MM:SS_ , start of the slice region for the data-set. Is ignored if `slice` is not checked.                                                                                                                                                                                                                                                                                                                     |
| *End*                  | Lineedit            |  Datetime in format _YYYY-MM-DD HH:MM:SS_ , end of the slice region for the data-set. Is ignored if `slice` is not checked.                                                                                                                                                                                                                                                                                                                     |

[url:isin]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.isin.html>