# Node: Generate Signal

Generate a timeseries of a sinusoidal signal based on governing equation (simple tide, Ferris 1952, Xia et al 2007), where the number of partial waves and their parameters (amplitude, angular velocity, phase shift) are given as inputs.

---

### Basic Usage
1. Generate parameters of the partial waves with node [FFT][url:fft] or create such a table in excel manually and read it with [Read XLS][url:readxls] node 
2. Pass these parameters into input terminal `tides`
3. Specify the curve label in `Curve Label`
4. Select the governing equation for signal generation in `Governing Equation`
5. Set the start, stop datetimes and timestep duration of a generated signal in `Time Options`. Note: the phase shift (in table in `tides`) has been estimated for some specific moment in time, therefore generate the signal starting at the same moment.
6. If the Ferris or Xia equation is used, specify parameters in corresponding groups `Ferris Parameters` and `Xia Parameters` respectively.
7. Generated timeseries is located in the output terminal `sig`

### Background
At first step node read partial waves parameters from terminal `tides`. The set of equations will be generated for each partial wave (tide) that is specified in table in `tides`. Equation within this set are generated in the following way:
 - take governing equation
 - take amplitude, angular velocity, phase shift parameters of a single partial tide in `tides`
 - substitute unknown amplitude, angular velocity, phase shift in the governing equation with gathered values
 - save this equation into the set and proceed with next partial tide

At the end, the final signal equation is computed as the superposition of all equations within the set and the constant from Ui's parameter `Constant to add`.

Following governing equations are available:
 - simple tide (*y(t) = y0 + A*cos(omega*t + phi)*)
 - groundwater in a confined aquifer after [Ferris 1952][url:ferris]
 - groundwater in a leaky aquifer after [Xia et al 2007][url:xia]

### Input terminals
- ***tides:*** *\<pandas.DataFrame\> object* - table with the partial waves parameters (amplitude, angular velocity, phase shift). Can be generated with [FFT][url:fft] node or created manually in Excel and read with [Read XLS][url:readxls] node 

### Output terminals
- ***sig:*** *\<pandas.DataFrame\> object* - generated signal timeseries

### Input
See description of the output table of the [FFT][url:fft] node 


### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ***Time Options***             | Group          |                                                                                                                                                                                                                                                          |
| *Start*             | LineEdit          |   Starting point in time (format *YYYY-MM-DD HH:MM:SS*) for a timeseries. Note: the phase shift (in table in `tides`) has been estimated for some specific moment in time, therefore generate the signal starting at the same moment.                                                                                                                                                                                                                                                                                                                  |
| *Stop*             | LineEdit          |   Stop timeseries at this point (format *YYYY-MM-DD HH:MM:SS*)                                                                                                                                                                                                                                                                                                |
| *Delta Time*             | SpinBox          |   Timestep duration in seconds                                                                                                                                                                                                                                                                                                                  |
| ***Ferris Parameters***             | Group          |                                                                                                                                                                                                                                                          |
| *Diffusivity*             | SpinBox          |   Diffusivity of the aquifer in [m**2/s].                                                                                                                                                                                                                                                                                                                  |
| *Distance to shore*             | SpinBox          |   Defines the position of interest. Distance between observation point and the shoreline in [m]                                                                                                                                                                                                                                                                                                                  |

| ***Xia Parameters***             | Group          |  
|                                                                                                                                                                                                                                                        | *Distance to shore*             | SpinBox          |   Defines the position of interest. Distance between observation point and the shoreline in [m]                                                                                                                                                                                                                                                                                                                  |
| *Skeleton compressibillity*             | SpinBox          |   Compressibility of the aquifer skeleton in [1/Pa]                                                                                                                                                                                                                                                                                                                   |
| *Water compressibillity*             | SpinBox          |   Porewater compressibility in [1/Pa]                                                                                                                                                                                                                                                                                                                   |
| *Porosity*             | SpinBox          |   Dimensionless porosity of the aquifer                                                                                                                                                                                                                                                                                                                  |
| *Roof length*             | SpinBox          |   The length in [m] of the underwater part of the aquifer that extends into the sea.                                                                                                                                                                                                                                                                                                                  |
| *Infinite Roof length*             | Checkbox          |   Check this to set the infinite length. In this case the parameter `Roof length` is ignored.                                                                                                                                                                                                                                                                                                                  |
| *Kf (roof)*             | SpinBox          |   The vertical hydraulic conductivity of the middle aquitard layer in [m/s]                                                                                                                                                                                                                                                                                                                  |
| *b (roof)*             | SpinBox          |   The thickness of the middle aquitard layer in [m]                                                                                                                                                                                                                                                                                                                  |
| *Kf (aquifer)*             | SpinBox          |   The horizontal hydraulic conductivity of the confined aquifer in [m/s]                                                                                                                                                                                                                                                                                                                  |
| *b (aquifer)*             | SpinBox          |   The thickness of the confined aquifer in [m]                                                                                                                                                                                                                                                                                                                  |
| *Kf (capping)*             | SpinBox          |   The horizontal hydraulic conductivity of the outlet-capping in [m/s]                                                                                                                                                                                                                                                                                                                  |
| *b (capping)*             | SpinBox          |   The thickness of the outlet-capping in [m]                                                                                                                                                                                                                                                                                                                  |
| *Specific Storage*             | Read Only          |   Specific storage in [1/m] that is calculated based on parameters `Skeleton compressibillity`, `Water compressibillity` and `Porosity`                                                                                                                                                                                                                                                                                                                  |


[url:devlin]: <https://scholar.google.com/scholar?q=A+spreadsheet+method+of+estimating+best%E2%80%90fit+hydraulic+gradients+using+head+data+from+multiple+wells&btnG=&hl=en&as_sdt=0%2C5>
[url:fft]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-FFT>
[url:readxls]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Read-XLS>
[url:ferris]: <https://scholar.google.com/scholar?q=Cyclic+fluctuations+of+water+level+as+a+basis+for+determining+aquifer+transmissibility&btnG=&hl=en&as_sdt=0%2C5>
[url:xia]: <https://scholar.google.com/scholar?q=Tidal+wave+propagation+in+a+coastal+aquifer%3A+Effects+of+leakages+through+its+submarine+outlet-capping+and+offshore+roof&btnG=&hl=en&as_sdt=0%2C5>