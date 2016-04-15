# Node: Hydraulic Gradient

Calculate mean hydraulic gradient in a multiwell system based on [Devlin 2003][url:devlin] method.

---

### Basic Usage
1. Pass table with hydrographs into node's terminal `data`
2. Pass table with well coordinates into node's terminal `coord` (see the format of this table below)
3. Select column with datetime in `Datetime`
4. Set specific timestep (YYYY-MM-DD HH:MM:SS) in  `Timestep` to calculate gradient at a specific timestep (see results in `Gradient`, `Direction`)...
5. or click on the button `Calculate all timesteps` and access the result in terminal `All`


### Background
The [Devlin 2003][url:devlin]  method is applied to a multiwell system to calculate mean gradient. See module `lib.functions.devlin2003` for details.

### Input terminals
- ***data:*** *\<pandas.DataFrame\> object* - table with the hydrograph data (SI units -- meters)
- ***coord:*** *\<pandas.DataFrame\> object* - table with coordinates of the wells (see format below) (SI units -- meters)

### Output terminals
- ***this:*** *\<pandas.DataFrame\> object* - table with x,y coordinates of wells and z-values picked from the selected timestep.
- ***All:*** *\<pandas.DataFrame\> object* - table with gradient magnitude and direction for each timestep.

### Input
Units of both `coord` and `data` are -- meters. Table in the terminal `coord` must have specific format. The row indexes must be strings with same names as the corresponding column names in the table in the terminal `data`. See scheme below.
![example of the tables `coords` and `data`](https://cloud.githubusercontent.com/assets/14345411/14092383/b9b3abbe-f546-11e5-86cf-df656f7b5218.png)

### Output
Table in the terminal `All` has three columns: "Datetime", "direction" and "gradient". The second and third columns give a true bearing (angle in a clockwise direction from north) and the magnitude of the calculated gradient respectively.

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ***Well X/Y coordinates***             | Group          |                                                                                                                                                                                                                                                          |
| *x*             | ComboBox          |   Column name with x coordinates of the wells in a table in terminal `coords`.                                                                                                                                                                                                                                                                                                                  |
| *y*             | ComboBox          |   Column name with y coordinates of the wells in a table in terminal `coords`.                                                                                                                                                                                                                                                                                                                  |
| *Datetime*             | ComboBox          |   Column name with datetime data in a table in terminal `data`.                                                                                                                                                                                                                                                                                                                  |
| *Timestep*             | LineEdit          |   Timestep in format `YYYY-MM-DD HH:MM:SS` to calculate gradient at a single moment.                                                                                                                                                                                                                                                                                                                  |
| *Gradient*             | Read Only          |   Calculated gradient magnitude at a timestep given in `Timestep`                                                                                                                                                                                                                                                                                                                  |
| *Gradient*             | Read Only          |   Calculated gradient direction (true bearing) at a timestep given in `Timestep`                                                                                                                                                                                                                                                                                                                  |
| *Calculate all timesteps*             | Pushbutton          |   Calculate gradient for each timestep and place result in the terminal `All`.                                                                                                                                                                                                                                                                                                                  |


[url:devlin]: <https://scholar.google.com/scholar?q=A+spreadsheet+method+of+estimating+best%E2%80%90fit+hydraulic+gradients+using+head+data+from+multiple+wells&btnG=&hl=en&as_sdt=0%2C5>