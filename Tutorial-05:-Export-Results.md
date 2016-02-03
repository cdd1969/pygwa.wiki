# Tutorial 05: Export Results

This tutorial explains how to export the results to Excel-spreadsheet or to ASCII file. As example, here the time-averaged data from [this tutorial][tutorial04] will be exported.

##### Step 1
Repeat steps 1-3 from tutorial [serfes1991][tutorial04].

<a href="https://cloud.githubusercontent.com/assets/14345411/12782576/75a3d1dc-ca7c-11e5-912c-c807bc252af7.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12782576/75a3d1dc-ca7c-11e5-912c-c807bc252af7.png" width="30%" ></a>

##### Step 2 (export using buffer)
Select the node "QuickView.0" and click on *View Table* button. A new window labeled "QuickView: Table View" pops-up. Next you need to select all cells in the table by pressing Ctrl+A and then Ctrl+C (alternatively from context menu: *rmb > copy all*). Now the data-set is in the buffer. Open your favorite spread-sheet software (i.e. Excel, Libre Office Calc) or text-editor and paste data by pressing Ctrl+V.

##### Step 2 (export to spreadsheet)
Add new node of type **toXLS** and connect it to "Serfes Filter.0"'s output terminal. Now in the *Node Controls* of "toXLS.0" click button *Save file*.

<a href="https://cloud.githubusercontent.com/assets/14345411/12782575/75a19f5c-ca7c-11e5-9bf4-fa5fe6dd057c.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12782575/75a19f5c-ca7c-11e5-9bf4-fa5fe6dd057c.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial04]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-04:-Apply-Serfes1991-Filter-(Time-Averaging)>
[serfes91]: <my_link>