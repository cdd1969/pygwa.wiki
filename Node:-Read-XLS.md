# Node <Read XLS>
Node is able to read Excel spreadsheets (*.xls, *.xlsx) into program. It is suggested to follow spreadsheet [formatting rules](#basic-usage) to minimize the usage of node ui parameters.

---

### Basic Usage
1. Prepare spreadsheet (place data into columns and let the upper row be the column labels)
2. Select spreadsheet file by clicking *Select File* in node ui
3. Load spreadsheet by clicking on 'Load File' button
4. Hover mouse on the node's *output* terminal, to check if data has been loaded correctly


### Background
Internally the [pandas.read_excel()][url:read_excel] function is used for processing.

### Node Input
*\<emty\>  (no input)*

### Node Output
*\<pandas.DataFrame\> object*

### UI description
The description of most of the parameters is omitted (refer to original function's documentation [here][url:read_excel]).

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Select File*             | PushButton          |  Toggle FileDialog to choose ASCII data-file. Whenever the file is successfully chosen, the button will become flat, and it's tooltip will reflect the filename. This filename will be passed as the first argument to *read_csv()*                                                                                                                                                                                                                                                                                                                   |
| *Load File*               | PushButton          |  Load selected file into memory by executing the *read_csv()* function. If the file has been loaded successfully, the output will be placed into the output terminal of the node                                                                                                                                                                                                                                                                                                                                                                               |

[url:read_excel]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.read_excel.html>