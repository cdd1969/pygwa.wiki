# Node: Match Peaks

Node is able to match two sets of peaks (a set of peaks can be generated with node [Detect Peaks][node: Detect Peaks]), based on closest time criteria. This can be useful, when original time-series do not start at the same time.

---

### Basic Usage
1. Create set of WATER detected peaks with the node [Detect Peaks][node: Detect Peaks]. Pass it to terminal `W_peaks`
1. Create set of GROUNDWATER detected peaks with the node [Detect Peaks][node: Detect Peaks]. Pass it to terminal `GW_peaks`
3. Select datetime column in `Match Column`, based on which peaks will be matched.
4. Make sure that all peaks are matched in `MATCHED/PEAKS`.
4. Select column with datetime in `datetime`
5. Set in `order` the number of points on each side of an extrema value to use for the comparison when detecting peaks (see documentation for parameter *order* [here][url:argrelextrema])
6. OPTIONALLY. Plausibility check.
  1. Set the awaited time-period between two neighbor minima/maxima peaks (i.e. 12.42 hours) in `T`
  2. Set in `hMargin` the number of hours used for correction of `T`.
  3. Hit the `Plot` button to view results


### Background
Script processes table in `W_peaks` row-wise and for each row matches a peak based on selection criteria from table `GW_peaks`. Finally creates a table with matched information, which is available in terminal `matched`

### Input terminals
- ***W_peaks:*** *\<pandas.DataFrame\> object* - peaks detected in a water hydrograph (can be generated with node [Detect Peaks][node: Detect Peaks])
- ***GW_peaks:*** *\<pandas.DataFrame\> object* - peaks detected in a groundwater hydrograph (can be generated with node [Detect Peaks][node: Detect Peaks])

### Output terminals
- ***matched:*** *\<pandas.DataFrame\> object*

### Output

The output table in terminal `matched` gives information about matched peaks of two sets. It has following columns:
- ***N, ind_min, ind_max, time_min, time_max, val_min, val_max, tidal_range, name***: information copied from table in terminal `W_peaks` (see explanation in node [Detect Peaks][node: Detect Peaks_output]).
- ***md_N, md_ind_min, md_ind_max, md_time_min, md_time_max, md_val_min, md_val_max, md_tidal_range, md_name***: info about a matched peak picked from table in terminal `GW_peaks` (see explanation in node [Detect Peaks][node: Detect Peaks_output]).


### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Match Option*             | ComboBox          |   The method that will be used for matching.                                                                                                                                                                                                                                                                                                                  |
| ***Closest Time***             |           |                                                                                                                                                                                                                                                                                                                  
| *Match Column*             | ComboBox          |  Datetime column, based on which the matching will be performed.
| *side*             | ComboBox          |  Determines the relative position of the groundwater peak (from `GW_peaks`) peak to the given water peak (from `W_peaks`) during the matching procedure.<ul><li>right (>=t) - groundwater-peak will be searched after or at the time of water-peak</li><li>right (>t) - groundwater-peak will be searched strictly after the time of water-peak</li><li>left (<=t) - groundwater-peak will be searched before or at the time of water-peak</li><li>left (\<t) - groundwater-peak will be searched strictly before the time of water-peak</li><li>both - groundwater-peak will be searched before or after the time of water-peak</li></ul>
| *use_window*             | Checkbox          |  Flag to use specific time-window as a match parameter for groundwater peak.For example, with enabling this parameter and setting `window=2` you may match groundwater-peaks that occurred within 2 hours time-window of given water-peaks datetimes. In other words with **t** being the datetime of water-peak the groundwater peak will be searched within region **[t-window; t+window]**.
| *window*             | Spinbox          |  Number of hours of time-window. For example, with enabling `use_window` parameter and setting `window=2` you may match groundwater-peaks that occurred within 2 hours time-window of given water-peaks datetimes. In other words with **t** being the datetime of water-peak the groundwater peak will be searched within region **[t-window; t+window]**.
| *MATCHED/PEAKS*             | ReadOnly          |  This field shows how many peaks were successfully matched. The first value before slash is the number of matched peaks, and the value after slash is the total number of peaks.

[node: Detect Peaks]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Detect-Peaks>
[node: Detect Peaks_output]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Detect-Peaks#output>