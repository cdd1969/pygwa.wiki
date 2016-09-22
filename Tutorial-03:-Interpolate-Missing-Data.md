# Tutorial 03: Interpolate Missing Data

Sometimes the data contains missing values. This tutorial shows how to use the tool to interpolate (*note: NOT extrapolate!*) those NaNs.

The relevant flowchart can be found here: *[/examples/tutorials/03_Extrapolate_NaNs.fc](https://github.com/cdd1969/pygwa/tree/master/examples/tutorials/03_Extrapolate_NaNs.fc)*
***

##### Step 1
Load the test-data with missing values in a similar manner as described in the [first tutorial][tutorial01], but this time pass the sheetname -- "missing". Select node "Quick View.0" and take a look at the columns that were loaded. Notice that the columns "GW1" and "GW3" are of type "object" and not "float64" as expected (water-level measurements). If we open data with a Table View (node "Quick View.0", button "View Table") or in a spreadsheet editor, we will see that some values are written as "---" and others as blank cells. Those cells that are blank - are automatically detected as NaN-values, however the "---" char-sequence has to be explicitly changed to NaNs.

<a href="https://cloud.githubusercontent.com/assets/14345411/18757775/a04fc708-80f5-11e6-818f-569333f3aea3.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18757775/a04fc708-80f5-11e6-818f-569333f3aea3.png" width="30%" ></a>

##### Step 2
In order to let PyGWA understand that "---" is a missing value and not a text, type "---" in the *na_values* parameter of the "Read XLS.0" node. Reload the data-file by clicking *Load File* once again. Now check the loaded table by selecting node "Quick View.0". Now columns "GW1" and "GW33" are of type "float64", and all missing values are detected.

<a href="https://cloud.githubusercontent.com/assets/14345411/18757776/a06bd02e-80f5-11e6-9806-69c83240ff37.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18757776/a06bd02e-80f5-11e6-9806-69c83240ff37.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/18757777/a071f9f4-80f5-11e6-93ce-e9449b15ce66.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18757777/a071f9f4-80f5-11e6-93ce-e9449b15ce66.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/18757778/a07233ba-80f5-11e6-9730-54b67fa10dd6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/18757778/a07233ba-80f5-11e6-9730-54b67fa10dd6.png" width="30%" ></a>

##### Step 3
Add an ***Interpolate*** node to a flowchart canvas and pass the input data by connecting node terminals. You will notice a busy-cursor for a moment, which indicates that the interpolation actually takes some time. Now select the node "Interpolate.0". A sub-menu is created for each passed column of the data-set. When expanded, parameters *NaNs before* and *NaNs after* show the number of missing points within the data-column before and after the interpolation takes place. Obviously if *NaNs before* is 0 then the interpolation is not applied.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729386/bf1cd95a-c926-11e5-9dea-6ad9bb13c40e.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729386/bf1cd95a-c926-11e5-9dea-6ad9bb13c40e.png" width="30%" ></a>

##### Step 4
Open sub-menu "GW1". Parameter *NaNs before* is 91 and *NaNs after* is 0. This means that 91 missing values were interpolated successfully. Click *Plot* to visualize the result of the interpolation. Top subplot shows interpolated values in red color (in blue - original). Bottom subplot shows the final results. As shown on the plot, the interpolation is linear, which is not appropriate while simulating sinusoidal water-level fluctuations. Now change the *method* to "polynomial", *order* to "3" and click *Plot* once again: the interpolation looks better, but the interpolated low-water peak has a too low value.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729387/bf1ddba2-c926-11e5-8d6f-c50e14d36490.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729387/bf1ddba2-c926-11e5-8d6f-c50e14d36490.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729394/cac3298a-c926-11e5-8b66-5627fc2ff369.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729394/cac3298a-c926-11e5-8b66-5627fc2ff369.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729396/cac9e310-c926-11e5-8b13-1589903150ad.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729396/cac9e310-c926-11e5-8b13-1589903150ad.png" width="30%" ></a>

##### Step 5
One solution of this problem can be to insert the approximate point manually: in this case it makes sense to set the low-water peak. Open data-file in a spreadsheet editor (e.g. Excel) and change the cell at column "GW1" and row with A=64 (A is the first column) to "-0.05". Save data-file. Switch back to PyGWA, select node "Read XLS.0" and reload data by clicking *Load File*. Select "Interpolate.0" and see the interpolation results for "GW1" hitting *Plot* button: looks much better.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729409/d783fa64-c926-11e5-8022-c19a2c8e3e45.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729409/d783fa64-c926-11e5-8022-c19a2c8e3e45.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729410/d7843b3c-c926-11e5-9c58-c882b8b44da1.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729410/d7843b3c-c926-11e5-9c58-c882b8b44da1.png" width="30%" ></a>

##### Step 6
Lets proceed with *GW3*. This timeseries has 5 patches of missing data in total. First three patches do not cause any problem (even linear interpolation can be applied there), but the last two - do. Let's try to apply interpolation *method* "cubic". This does not looks good: number of peaks is incorrect (see screenshots below). Lets apply the same technique, described in **step 5**: set manually some points. Open data-file in a Spreadsheet editor and manually set the following cells for column "GW3":
- A=257, value=1.01 (A=257 is the row where first column (indexed "A") has value of 257)
- A=227, value=0.47
- A=302, value=0.56
- A=557, value=1.2
- A=530, value=0.8
- A=604, value=0.98

Save the data-file, reload it. Check interpolation results now: looks good.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729411/d797e29a-c926-11e5-8a8e-a5c867557ef3.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729411/d797e29a-c926-11e5-8a8e-a5c867557ef3.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729408/d7819602-c926-11e5-8e0d-a7575dacbc86.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729408/d7819602-c926-11e5-8e0d-a7575dacbc86.png" width="30%" ></a>

##### Step 7
You may want to examine the interpolation in another way. Add a new node **Quick View** and connect it to the node "Interpolate.0". Open *Table View*. Two new columns have appeared "GW1\_interpolated" and "GW3\_interpolated".

<a href="https://cloud.githubusercontent.com/assets/14345411/12729416/db64b556-c926-11e5-8da2-81f53e910938.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729416/db64b556-c926-11e5-8da2-81f53e910938.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729421/deeedaf8-c926-11e5-86be-49c2fdd02d33.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729421/deeedaf8-c926-11e5-86be-49c2fdd02d33.png" width="30%" ></a>

[test_data_missing]: <https://github.com/cdd1969/pygwa/tree/tutorials/test_data_missing.xlsx>
[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
***