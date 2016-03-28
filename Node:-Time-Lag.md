# Node: Time Lag
Calculate time lag value based on the method of [Erskine 1991][url:erskine].

---

### Basic Usage
1. Pass table with groundwater observations to terminal `df_gw`
2. Select datetime column in `gw_dtime`
3. Pass table with complete river observations to terminal `df_w`
4. Select datetime column in `river_dtime`
5. Pass tidal efficiency value to terminal `E`
6. Select method in `method`


### Background
Calculations are done after method suggested by [Erskine 1991][url:erskine] and are implemented in module `lib.functions.TimeLag` within function `timelag_erskine1991_method`.

### Input terminals
- ***df_w:*** *\<pandas.DataFrame\> object* - table with groundwater well observations.

- ***df_gw:*** *\<pandas.DataFrame\> object* - table with hydrograph of the river. These measurements are usually done with smaller time-step between readings (e.g. 1 minute) compared to groundwater measurements.

- ***E:*** *\<float\>* - tidal efficiency factor (can be calculated with [Tidal Efficiency][url:E] node).

### Output terminals
- ***tlag:*** *\<datetime.datetime.timedelta\> object*

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *river*             | ComboBox          |   Column with data of the river hydrograph from table in terminal `df_w`.                                                                                                                                                                                                                                                                                                               |
| *river_dtime*             | ComboBox          |   Column with datetime of the river hydrograph from table in terminal `df_w`.                                                                                                                                                                                                                                                                                                                    |
| *gw*             | ComboBox          |   Column with data of the groundwater hydrograph from table in terminal `df_gw`.                                                                                                                                                                                                                                                                                                             |
| *gw_dtime*             | ComboBox          |   Column with datetime of the groundwater hydrograph from table in terminal `df_gw`.                                                                                                                                                                                                                                                                                                                  |
| *method*             | ComboBox          |   The method that will be used for calculations.                                                                                                                                                                                                                                                                                                                  |
| ***Tidal Efficiency Params***             |    Group       |                                                                                                                                                                                                                                                                                                                  
| *Tidal Efficiency*             | SpinBox          |  Value of the tidal efficiency factor.
| *Set \`E\` manually*             | CheckBox          |  If checked - will read value from parameter `Tidal Efficiency`, if not - will use value from terminal `E`.
| ***Time Lag Params***             |    Group       |  
| *t1*             | SpinBox          |   Number of minutes. The left border of the awaited time lag range *[t1:t2]* that will be used for iteration.                                                                                                                                                                                                                                                                                                                 |
| *t2*             | SpinBox          |   Number of minutes. The right border of the awaited time lag range *[t1:t2]* that will be used for iteration.                                                                                                                                                                                                                                                                                                               |
| *t_step*             | SpinBox          |   Number of minutes. The step that will used for iteration of the time-lag range *[t1:t2]* (e.g. if `t_step=2` the time lag will be determined from values [t1, t1+2, t1+4, ... t2]). Note that river hydrograph **must** have values at all checked time-lag datetimes (see code)!                                                                                                                                                                                                                                                                                                                |
| *tlag =*             | Read Only          |   Calculated timelag                                                                                                                                                                                                                                                                                                                  |

[url:erskine]: <https://scholar.google.com/scholar?
[url:E]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Tidal-Efficiency>
[node: Detect Peaks]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Detect-Peaks>