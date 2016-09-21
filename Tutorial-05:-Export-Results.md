# Tutorial 05: Export Results

This tutorial explains how to extract data-tables from PyGWA and save them locally on the computer. Since PyGWA mainly works with the tabular data, the export option into a spreadsheet or a ASCII-file is considered. In this tutorial we will save results of the calculation (from [this tutorial][tutorial04]) into an Excel-spreadsheets.

***

##### Step 1
Repeat steps 1-3 from tutorial [Apply Serfes1991 Filter][tutorial04].

<a href="https://cloud.githubusercontent.com/assets/14345411/12782576/75a3d1dc-ca7c-11e5-912c-c807bc252af7.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12782576/75a3d1dc-ca7c-11e5-912c-c807bc252af7.png" width="30%" ></a>

##### Step 2 (export using buffer)
Select the node "Quick View.0" and click on *View Table* button. A new window labeled "QuickView: Table View" pops-up. Select all cells in the table by pressing `Ctrl+A` and copy by pressing `Ctrl+C` (alternatively from context menu: `RMB > copy all`). Now the data-set is in the buffer. Open your favorite spreadsheet software (e.g. Excel, Libre Office Calc) or text-editor and paste data by pressing `Ctrl+V`.

##### Step 2 (direct export into spreadsheet)
Add a new node of type **Write XLS** and connect it with the "Serfes Filter.0"'s output terminal. Now in the *Node Controls* of "Write XLS.0" click the button *Save file*.

<a href="https://cloud.githubusercontent.com/assets/14345411/12782575/75a19f5c-ca7c-11e5-9bf4-fa5fe6dd057c.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12782575/75a19f5c-ca7c-11e5-9bf4-fa5fe6dd057c.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial04]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-04:-Apply-Serfes1991-Filter-(Time-Averaging)>