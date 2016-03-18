# Node: Write XLS
Node is able to export data-table from program into Excel spreadsheets.

---

### Basic Usage
1. Find the table you want to export in any output terminal of any node.
2. Pass table into node's terminal `In`
3. Click on *Save File* button

### Background
Internally the [pandas.DataFrame.to_excel()][url:to_excel] method of a *DataFrame* object is used for processing.

### Input terminals
- ***In:*** *\<pandas.DataFrame\> object*

### Output terminals
- ***(no output)***

### UI description
See original function's documentation [here][url:to_excel]). Note that it is possible to manually pass parameters to `.to_excel()` method specifying them within node's ui *Additional parameters* text-box (params have to be written in python dictionary syntax)

[url:to_excel]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.to_excel.html>