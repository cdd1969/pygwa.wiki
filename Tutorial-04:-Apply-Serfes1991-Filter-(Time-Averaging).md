# Tutorial 04: Apply Serfes1991 Filter (Time-Averaging)

##### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Additionally add node **Serfes Filter** and connect it with "readXLS.0".

<a href="[tutorial01]"><img src="[tutorial01]" width="30%" ></a>

##### Step 2
Now select node "Serfes Filter.0" and take a look at *Node Controls*. Select a column with date-time information in *datetime*. Then hit the button *Calculate N* to get the number of measurements per day in current data-set automatically or manually type an integer (not recommended). An integer appears in the field *N* of *Node Controls*. This *N* is required for further processing (see [method description][serfes91] for details).


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[serfes91]: <my_link>