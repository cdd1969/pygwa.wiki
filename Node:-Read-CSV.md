# Node: Read CSV

***NOTE: This node is deprecated, it is recommended to use node [Read XLS][url:read_xls]***

Node is able to read CSV datasets into the memory. The input ASCII file must contain column-based data separated wtih some specific symbol (usually with ';' or ','). This file also usually contains a header row, with column names.

---
### Background
Internally the [pandas][url:pandas] module is used for processing, namely the function [pandas.read_csv()][url:read_csv]. Basically, this node is the GUI to the mentioned function. Most of the `read_csv()` optional arguments are available with similar names within the node's ui. You may also pass non-described parameters via text-box *Manual parameters*.

### Input terminals
- ***(no input)***

### Output terminals
- ***Out:*** *\<pandas.DataFrame\> object*

### UI description
The description of the majority of ui-parameters is omitted (referred to original function's documentation [here][url:read_csv]). Below follows the descrption of parameters
 - that need a comment (*date_parser*)
 - that have been altered (*header*) 
 - that are newly introduced (all others)

**NOTE:** all string based parameters will be first evaluated by python with `eval()` function before being passed to *read_csv()*

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Select File*             | PushButton          |  Toggle FileDialog to choose ASCII data-file. Whenever the file is successfully chosen, the button will become flat, and it's tooltip will reflect the filename. This filename will be passed as the first argument to *read_csv()*                                                                                                                                                                                                                                                                                                                   |
| *header*                  | LineEdit            |  Same as in *read_csv()*. But the default value is set to `0` not taking into account possible definition of the `names` argument. Originally it *"defaults to `0` if no `names` passed, otherwise `None`"*                                                                                                                                                                                                                                                                                                                                           |
| *date_parser*             | LineEdit            |  This parameter has not been changed. But a couple of comments may be helpful. As stated by `pandas.read_csv()` documentation, a function must be passed here. Usually a formatted string needs to be converted into datetime object. Therefore a *date_parser* function may look like `lambda x: datetime.datetime.strptime(x, '%d.%m.%Y %H:%M')`. This example demostrates how to convert string of format *06.08.1991 12:30* into datetime object. For more information about datetime formats visit [python documentation][url:strptime]. The parameter *date_parser* also allows to combine several string columns into one datetime object. As example let's assume that column-1 contains date `10.12.2015`, and the column-2 -- time in `23:10:00'`. Following lambda function can convert these two columns into a single object: `lambda x1, x2: datetime.datetime.strptime(x1+' '+x2, '%d.%m.%Y %H:%M:%S')`.                                                                                                            |
| *Manually set parameters* | CheckBox            |  Toggle manual parameter input. Since not all arguments of the *read_csv()* function have an ui control in this node, the user might want to pass them. In that case, this CheckBox has to be switched-on and **ALL** optional arguments should be written in the form of python dictionary within the underlying TextBox *Manual parameter*. In other words, switching this option to True results in ignoring all the previous settings (except *Select File*) and running `read_csv(filename, **kwargs)`, where `**kwargs` are taken from the TextBox *Manual parameter*     |
| *Manual parameter*        | TextBox             |  String that will be evaluated into python dictionary with optional arguments, which will be passed as `**kwargs`.                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| *Load File*               | PushButton          |  Load selected file into memory by executing the *read_csv()* function. If the file has been loaded successfully, the output will be placed into the output terminal of the node                                                                                                                                                                                                                                                                                                                                                                               |

[url:pandas]: <http://pandas.pydata.org/>
[url:read_csv]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.read_csv.html#pandas-read-csv>
[url:strptime]: <https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior>
[url:read_xls]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Read-XLS>