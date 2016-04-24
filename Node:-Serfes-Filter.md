# Node: Serfes Filter

Apply [Serfes filter][url:serfes] (estimation of a mean value of 72 hours measurements) to a hydrograph.

---

### Basic Usage
1. Pass table into node's terminal `In`
2. Select column with datetime in `datetime`
3. Click on `Calculate N` button to get number of measurements in 24 hours
4. Make sure that the calculated value `N` is correct (if not - change it manually)
5. Click on `Apply Filter` button
6. Result is stored in terminal `Out`

### Background
The [Serfes filster][url:serfes] is applied independently to each selected column in a given table. See module `lib.functions.filterSerfes1991` for details.

### Input terminals
- ***In:*** *\<pandas.DataFrame\> object* - table with the hydrograph data

### Output terminals
- ***Out:*** *\<pandas.DataFrame\> object* - table with the processed data

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *datetime*             | ComboBox          |   Column name with datetime data in a table in terminal `In`.                                                                                                                                                                                                                                                                                                                  |
| *N*             | LineEdit          |   Integer, number of measurements per 24 hours. Can be calculated automatically with button `Calculate N`.                                                                                                                                                                                                                                                                                                                  |
| *Calculate N*             | Pushbutton          |   Automatically calculate `N`.                                                                                                                                                                                                                                                                                                                  |
| *verbose*             | Checkbox          |  Toggle verbose output. If checked - all three iterations (see serfes method) are saved in the output table. If not checked - only the final iteration.                                                                                                                                                                                                                                                                                                                |
| *Keep Original Data*             | Checkbox          |  Toggle copying data from input table to the output. If checked - all input data is saved in the output table. If not checked - only the filtered results are saved.                                                                                                                                                                                                                                                                                                                |
| ***Apply to columns***             | Group          |  Here select columns, to which the filter will be applied.                                                                                                                                                                                                                                                                                                                |
| *Apply Filter*             | Pushbutton          |   Apply Serfes Filter and store the output in the terminal `Out`.                                                                                                                                                                                                                                                                                                                  |


[url:serfes]: <https://scholar.google.com/scholar?q=Determining+the+mean+hydraulic+gradient+of+ground+water+affected+by+tidal+fluctuations&btnG=&hl=en&as_sdt=0%2C5>