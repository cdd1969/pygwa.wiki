# Tutorial 08: Calculate Tidal Efficiency Factor

As tidal influenced groundwater propagates into the aquifer,the pressure fluctuation are damped. The damping occurs in two phenomena:

1. amplitude decrease of the fluctuation
2. shift in time of the peak occurrence

The amplitude decrease can be described with a *Tidal Efficiency Factor*. In the simplest form, this factor is the ratio of the fluctuation amplitude in ground- and canal-water.

Here we will find out how to calculate this *Tidal Efficiency Factor* with several methods in PyGWA.

#### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Add two nodes of type **Detect Peaks** (they are named as "peak_river" and "peak_gw1" on the screenshot below) and find the peaks for "River" and "Well\_1" hydrographs (see [this tutorial][tutorial06] for details).

<a href="https://cloud.githubusercontent.com/assets/14345411/12820905/5a666dfe-cb61-11e5-8ec9-cfc991ff4da6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12820905/5a666dfe-cb61-11e5-8ec9-cfc991ff4da6.png" width="30%" ></a>

#### Step 2
Now we need to match peaks of "River" and "Well_1". Practically, for each fluctuation in "River" find a corresponding fluctuation in "Well_1" (**note: a corresponding peak will be most likely delayed in time**). Add a new node **Match Peaks** and pass the required data to the input terminals ("W_peaks" - canal water peaks; "GW_peaks" - groundwater peaks). In this example we would do the matching based on the following criterea:
- the groundwater *min* peak is the nearest (in time-span) to the canal *min* peak
- peaks in groundwater should not be delayed more than 1 hours in comparison to the canal peaks.

Select the node and proceed with setting parameters^ *Match Option* - "Closest Time"; *Match Column* - "time_min"; *side* - "right (>=t)", *use_window* - True; *window* - "1". Also add **QuickView** node to view the results of matching. Result is a table with following 16 columns (first 8 columns describe the data-set passed to "W_peaks" terminal, the last 8 columns have prefix "md_" and describe **m**atche**d** peaks from the data-set in terminal "GW_peaks"):
- **N**: index of the tidal cycle
- **ind_min**: index of the current low-water peak value within the original hydrograph array.
- **ind_max**: index of the current high-water peak value within the original hydrograph array.
- **time_min**: date-time of the current low-water peak.
- **time_max**: date-time of the current high-water peak.
- **val_min**: actually the value of the current low-water peak.
- **val_max**: actually the value of the current high-water peak.
- **tidehub**: difference between "val_min" and "val_max"
- another 8 columns with prefix **md_** are analogous and describe **m**atche**d** data.


<a href="https://cloud.githubusercontent.com/assets/14345411/12820906/5a693ffc-cb61-11e5-9106-6fea992354a6.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12820906/5a693ffc-cb61-11e5-9106-6fea992354a6.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12820910/5d024f24-cb61-11e5-81bd-b5e91de391c5.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12820910/5d024f24-cb61-11e5-81bd-b5e91de391c5.png" width="50%" ></a>


#### Step 3
Add node **tidalEfficiency** and connect it to original data-set (terminal *df*, acronym for "data-frame") and to matched peaks (terminal *matched_peaks*). Set proper values for parameters *river* (river hydrograph), *gw* (groundwater hydrograph) and *datetime* (column with date-time information). These three params are related to the original data-set passed to terminal *df*! Finally choose computation *method*. The determined Tidal Efficiency Factor will be displayed in *Node Controls* under *E =* and will be placed to the output terminal *E* of the node "tidalEfficiency.0"

<a href="https://cloud.githubusercontent.com/assets/14345411/12820952/980d634c-cb61-11e5-8af6-26685da1f619.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12820952/980d634c-cb61-11e5-8af6-26685da1f619.png" width="30%" ></a>

[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial06]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-06:-Detect-Peaks-in-Hydrograph>