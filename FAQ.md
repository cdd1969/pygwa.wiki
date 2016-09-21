#### 1. Lags when panning the flowchart's canvas. How can I get rid of them?
For now, this problem is not solved. Whith the increase of the number of nodes/connetions in a flowchart, lags start to occur during panning. Try decreasing number of nodes by breaking a single flowchart into couple of separate.

#### 2. Delay occurs when I click on a node.
When the node has a large table in one of it's terminals, the large pack of data is printed in the **Selected Node** sub-window. This printing is the source of lags. Try detaching this sub-window (double click on it's name) and closing it.

#### 3. I see red outline around one of the nodes. What is that?
A node that is outlined with red, experiences an error during the processing. Read an error message in the sub-window **Selected Node** and try to fix it (e.g. it could be a wrong parameter number).


#### 4. I have loaded the Excel spreadsheet successfully, but in a processing node I can not select column with "Datetime" -- datetime selection combobox is empty.
This problem is due to the wrong format of the datetime column. Try to pass the data-set to the "QuickView" node. There you should see that the datetime-column has \<str\>, \<unicode\> or \<object\> datatype. Try changing column datatype to \<datetime\> in Excel and re-saving the spreadsheet.

#### 5. Can I edit tables manually in PyGWA?
No. You have to export a table from PyGWA into another editing software