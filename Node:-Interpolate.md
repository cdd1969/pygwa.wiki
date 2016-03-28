# Node: Interpolate
Node can interpolate missing data (NaNs) in a given column of a table.

---

### Basic Usage
1. Pass table into node's terminal `In`. Note how column names appear in node's control UI.
3. In the node's control UI expand the column sub-menu, in which you want to interpolate the data.
4. Specify the interpolation parameters (interpolationMargin, method, order)
5. Make sure that `NaNs after` is zero
6. Output is stored in terminal `Out`

### Background
Node loads *pd.DataFrame* and creates an expandable sub-menu with parameters (in the UI controls) for each column of the table. Then the Node searches for `np.nan`(NaN) values. If *NaNs* are found, the so-called "missing-value-regions" (multiple NaN values and offset data values (referred further as "interpolationMargin") grouped together) are created to speed-up processing, by applying the interpolation-function only to these "regions" and not to the whole data-set. Finally the interpolation function is applied to the DataFrame column-wise with parameters specified in the GUI.

The processing is based on `createInterpolationRanges()` and `applyInterpolationBasedOnRanges()` functions from module ***/lib/functions/interpolate.py***. The actual data interpolation is performed with help of native [pandas.DataFrame.interpolate()][url:interpolate] method, with arguments gathered from GUI.

Whenever a parameter in the GUI is changed, the interpolation routine is executed.

### Node Input
- Terminal ***In***: *\<pandas.DataFrame\>*  - data to be interpolated

### Node Output
- Terminal ***Out***: *\<pandas.DataFrame\>* - data with interpolated values


### UI description

The table below explains parameter of a sub-menu that is created for each column of passed table.

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Entries*             | ReadOnly          |   Number of entries in the current column (or length of the 1D array).                                                                                                                                                                                                                                                                                                                  |
| *NaNs before*             | ReadOnly          |   Number of NaN values found in the current column in given table before interpolation.                                                                                                                                                                                                                                                                                                                  |
| *NaNs after*             | ReadOnly          |  Number of NaN values found in the current column after interpolation. Sometimes a wrong method, or an attempt to extrapolate missing values results in non-zero number of NaNs. This field is useful ton quickly check the results of interpolation (see also *Plot* button).                                                                                                                                                                                                                                                                                                               |
| *interpolateMargin*             | SpinBox          |  Number of non-NaN values to consider left and right from a NaN value. In other words, this parameter defines a region of data around missing value *X*, that will be used for the interpolation of *X*. For details see doc-string of the function *createInterpolationRanges()* in module ***/lib/functions/interpolate.py***                                                                                                                                                                                                                                                                                                                 |
| *method*             | ComboBox          |  Method of the interpolation. For sinusoidal signals it is suggested to use *polinomial*. This argument is passed to [pandas.DataFrame.interpolate()][url:interpolate]                                                                                                                                                        |       
| *order*             | SpinBox          |  Order of a Polynom or a Spline that is used for interpolation. This parameter is used only if *method* is set to *polynomial* or *spline*. This parameter value is passed to [pandas.DataFrame.interpolate()][url:interpolate] |         
| *\*\*kwargs*             | TextBox          |  All other arguments (except *method* and *order*) that will be passed to [pandas.DataFrame.interpolate()][url:interpolate]. They may include for example *axis*, *limit*, *inplace*, *limit_direction*, *downcast* and others. You should write them in form of python-dictionary (i.e. `{'axis': 1, 'limit_direction': 'both'}`). If *method* or *order* are passed here -- they are ignored, and taken from fields above.|         
| *Plot*             | Button          |  Show the results of the interpolation in a graphical form. Opens a new window with two subplots: the upper one shows original data in blue and interpolated values in red; the bottom subplot shows the output data after interpolation. This button very useful for finding correct parameters used for interpolation. Note, that this button is shown only for those columns, where NaNs values were detected (*NaNs before* > 0).|             


[url:interpolate]: <http://pandas.pydata.org/pandas-docs/version/0.17.1/generated/pandas.DataFrame.interpolate.html>