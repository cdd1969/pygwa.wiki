# Tutorial 03: Interpolate Missing Data

Sometimes the data contains missing values. This tutorial shows how to use the tool to interpolate (*note: NOT extrapolate!*) those NaNs.

The relevant flowchart can be found here: *[/examples/tutorials/03_Extrapolate_NaNs.fc](https://github.com/cdd1969/pygwa/tree/master/examples/tutorials/03_Extrapolate_NaNs.fc)*
***

##### Step 1
Load the [test-data with missing values][test_data_missing] in a similar manner as described in the [first tutorial][tutorial01]. Select node "Quick View.0" and take a look at the columns that were loaded: for some reason columns "Well\_1" and "Well\_3" are of type "object" and not "float64" as expected (since we have floating point data of water-level measurements). If we open the Excel-spreadsheet we will see, that some missing values are written as "---" and others as blank cells. Proceed to step 2 to learn how to fix that.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729383/bf160f76-c926-11e5-8ecd-988a1498d78a.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729383/bf160f76-c926-11e5-8ecd-988a1498d78a.png" width="30%" ></a>

##### Step 2
We need to let the program understand that "---" is a missing value and not a text. To do that type "---" in *na_values* parameter of the "Read XLS.0" node. After that reload the excel file by clicking *Load File* once again. Now check the loaded table by selecting node "Quick View.0". Now columns "Well\_1" and "Well\_3" are of type "float64", and *View Table* shows "nan" in cells with missing value.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729385/bf1a1670-c926-11e5-80b0-51aab556c9b3.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729385/bf1a1670-c926-11e5-80b0-51aab556c9b3.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729384/bf1908fc-c926-11e5-9ef9-dc7224f5d697.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729384/bf1908fc-c926-11e5-9ef9-dc7224f5d697.png" width="30%" ></a>

##### Step 3
Add node ***Interpolate*** to a flowchart canvas and pass the input data by connecting node terminals. You will notice a busy-cursor for a moment, which indicates that the interpolation actually takes some time. Now select the node "Interpolate.0". Within its *Node Controls* a sub-menu is created for each passed column of the data-set. When expanded, the key parameter *NaNs before* and *NaNs after* show number of missing point within the data-column before and after interpolation. Obviously if *NaNs before* is 0 then interpolation is not applied.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729386/bf1cd95a-c926-11e5-9dea-6ad9bb13c40e.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729386/bf1cd95a-c926-11e5-9dea-6ad9bb13c40e.png" width="30%" ></a>

##### Step 4
Open sub-menu "Well_1". Parameter *NaNs before* is 91 and *NaNs after* is 0. This means that 91 missing values were interpolated successfully. Click *Plot* to generate a pop-up window and actually see the result of interpolation. Top subplot shows in red color interpolated values (in blue - original). Bottom subplot shows in green how does the output look like (red+blue). As shown on plot, the interpolation is linear, but we need a smooth line simulating sinusoidal water-level fluctuations. Now change the *method* to "polynomial", *order* to "3" and click *Plot* once again. Now the interpolation looks better, but the interpolated low-water peak has too small value.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729387/bf1ddba2-c926-11e5-8d6f-c50e14d36490.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729387/bf1ddba2-c926-11e5-8d6f-c50e14d36490.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729394/cac3298a-c926-11e5-8b66-5627fc2ff369.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729394/cac3298a-c926-11e5-8b66-5627fc2ff369.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729396/cac9e310-c926-11e5-8b13-1589903150ad.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729396/cac9e310-c926-11e5-8b13-1589903150ad.png" width="30%" ></a>

##### Step 5
One work-around for this problem can be inserting the approximate point manually: in this case it makes sense to set the low-water peak. Open data-file in a spreadsheet editor (e.g. Excel) and change the cell at column "Well\_1" and row with A=64 (A is the first column) to "-0.05". Save data-file. Switch back to PyGWA, select node "Read XLS.0" and reload data by clicking *Load File*. Select "Interpolate.0" and see the interpolation results for "Well\_1" hitting *Plot* button. Now the interpolation looks much better.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729409/d783fa64-c926-11e5-8022-c19a2c8e3e45.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729409/d783fa64-c926-11e5-8022-c19a2c8e3e45.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729410/d7843b3c-c926-11e5-9c58-c882b8b44da1.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729410/d7843b3c-c926-11e5-9c58-c882b8b44da1.png" width="30%" ></a>

##### Step 6
Lets proceed with *Well\_3*. This timeseries has 5 patches of missing data. First three patches do not cause any problem (even linear interpolation can be applied there), but the last two - do. Lets try to apply interpolation *method* "cubic". This does not look good: number of peaks is incorrect (screenshot below). Lets apply the same technique, described in **step 5**: set manually some points. Open data-file in Excel and manually set the following cells for column "Well\_3":
- A=257, value=1.01 (A=257 is the row where first column A has value of 257)
- A=227, value=0.47
- A=302, value=0.56
- A=557, value=1.2
- A=530, value=0.8
- A=604, value=0.98

Save data-file, reload it. Check the interpolation results now (screenshot below). Looks good.

<a href="https://cloud.githubusercontent.com/assets/14345411/12729411/d797e29a-c926-11e5-8a8e-a5c867557ef3.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729411/d797e29a-c926-11e5-8a8e-a5c867557ef3.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729408/d7819602-c926-11e5-8e0d-a7575dacbc86.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729408/d7819602-c926-11e5-8e0d-a7575dacbc86.png" width="30%" ></a>

##### Step 7
You may want to examine the output of interpolation in another way. Add new node **Quick View** and connect it with the node "Interpolate.0". Open *Table View*. Two new columns have appeared "Well\_1\_interpolated" and "Well\_3\_interpolated".

<a href="https://cloud.githubusercontent.com/assets/14345411/12729416/db64b556-c926-11e5-8da2-81f53e910938.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729416/db64b556-c926-11e5-8da2-81f53e910938.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12729421/deeedaf8-c926-11e5-86be-49c2fdd02d33.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12729421/deeedaf8-c926-11e5-86be-49c2fdd02d33.png" width="30%" ></a>

[test_data_missing]: <https://github.com/cdd1969/pygwa/tree/tutorials/test_data_missing.xlsx>
[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
***
