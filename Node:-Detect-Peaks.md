# Node Detect Peaks

Node is able to find local peaks (minima/maxima) of a time-series. Additionally can perform plausibility check of detected peaks by measuring time between them. Detected peaks can be quickly visualized.

---

### Basic Usage
1. Find a table, which has at least two columns: with signal data (floats) and with datetime
2. Pass table into node's terminal `In`
3. Select column with data in `data`
4. Select column with datetime in `datetime`
5. Set in `order` the number of points on each side of an extrema value to use for the comparison when detecting peaks (see documentation for parameter *order* [here][url:argrelextrema])
6. OPTIONALLY. Plausibility check.
  1. Set the awaited time-period between two neighbor minima/maxima peaks (i.e. 12.42 hours) in `T`
  2. Set in `hMargin` the number of hours used for correction of `T`.
  3. Hit the `Plot` button to view results


### Background
For processing data, this node uses the function [scipy.signal.argrelextrema()][url:argrelextrema]. Minima and maxima peak indices are estimated separately as follows (with predefined comparators):
- maxima peak indices: `argrelextrema(signal, np.greater_equal, **kwargs)`
- minima peak indices: `argrelextrema(signal, np.less_equal, **kwargs)`

Afterwards, data corresponding to these indices is taken from input data-array.


### Input terminals
- ***In:*** *\<pandas.DataFrame\> object*

### Output terminals
- ***peaks:*** *\<pandas.DataFrame\> object*

### Output

The output table in terminal `peaks` gives information about detected peaks row-wise and has following columns:
- ***N***: index of a tidal cycle (both minima+maxima peaks)
- ***ind_min***: index of the detected minima peak within the original data array
- ***ind_max***: index of the detected maxima peak within the original data array
- ***time_min***: datetime of the detected minima peak
- ***time_max***: datetime of the detected maxima peak
- ***val_min***: value of the detected minima peak
- ***val_max***: value of the detected maxima peak
- ***time_diff***: time difference between minima and maxima peaks in a current tidal cycle
- ***tidal_range***: difference between **val_min** and **val_max** in a current tidal cycle
- ***check***: True/False shows whether the plausibility check was successful for a current row
- ***name***: name of the data-set's column that was processed


### UI description


| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *data*             | ComboBox          |   Column name with hydrograph data in table in `In`.                                                                                                                                                                                                                                                                                                                  |
| *datetime*             | ComboBox          |   Column name with datetime in table in `In`.                                                                                                                                                                                                                                                                                                                  |
| ***Peak Detection Params***             |           |                                                                                                                                                                                                                                                                                                                   |
| *order*             | SpinBox          |   How many points on each side of a point to use for the comparison to consider `comparator(n, n+x)` to be `True`. This parameter will be passed to [scipy.signal.argrelextrema()][url:argrelextrema] as optional argument *order*. For example if `order=20`, a peak will be found within a window of length of 1+20+20=41 data-points.                                                                                                                                                                                                                                                                                                                 |
| *mode*             | ComboBox          |   How the edges of the vector are treated. 'wrap' (wrap around) or 'clip' (treat overflow as the same as the last (or first) element). This parameter will be passed to [scipy.signal.argrelextrema()][url:argrelextrema] as optional argument *mode*.                                                                                                                                                                                                                                                                                                                  |
| ***Plausibility Check Params***             |           |                                                                                                                                                                                                                                                                                                                   |
| *T*             | TextEdit          |  `'None'` or awaited period of the signal in hours (e.g. 12.42 hours)
| *hMargin*             | Spinbox          |  Time-margin (in hours) to be used for comparison of real time difference *dt* between a min/max pair of detected peaks and the value in `T`. The plausibility check condition is `.5*T + hMargin <= dt <= .5*T + hMargin`.
| *Warnings*             | ReadOnly          |  Number of tidal cycles that did not pass the plausibility check. They can be visualized by clicking on `Plot` button.
| *Plot*             | Button          |  View the results.


[url:argrelextrema]: <http://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.argrelextrema.html#scipy.signal.argrelextrema>