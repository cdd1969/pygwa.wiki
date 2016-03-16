# Node: Read XLS
Node is able to read Excel spreadsheets (*.xls, *.xlsx) into program. It is suggested to follow spreadsheet [formatting rules](#basic-usage) to minimize the usage of node ui parameters.

---

### Basic Usage
1. Prepare spreadsheet:
   * place data into columns
   * let the upper row be the column labels
   * make sure to set datetime cell format on the datetime data (not text format)
2. Select spreadsheet file by clicking *Select File* in node ui
3. Load spreadsheet by clicking on *Load File* button
4. Hover mouse on the node's *output* terminal, to check if data has been loaded correctly


### Background
Internally the [pandas.read_excel()][url:read_excel] function is used for processing.

### Input terminals
***\<emty\>  (no input)***

### Output terminals
***output:*** *\<pandas.DataFrame\> object*

### UI description
The description of most of the parameters is omitted (refer to original function's documentation [here][url:read_excel]).

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Select File*             | PushButton          |  Toggle FileDialog to choose Excel data-file.                                                                                                                                                                                                                                                                                                                   |
| *Load File*               | PushButton          |  Load selected file into program by executing the *read_excel()* function. If the file is loaded successfully, then the result is placed into the output terminal of the node                                                                                                                                                                                                                                                                                                                                                                               |

[url:read_excel]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.read_excel.html>