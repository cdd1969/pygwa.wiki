# Node: Diffusivity (Ferris)
Calculate diffusivity (ratio of the transmissivity to the storage) of an aquifer based on equation of [Ferris][url:ferris] model. Two values of diffusivity are calculated from time lag and from tidal efficiency separately.

---

### Basic Usage
1. Pass tidal efficiency value to terminal `E`
2. Pass time lag value to terminal `tlag`
3. Set the distance from observation well to shore in `Distance`
4. Set the period of a governing tide in `Tide Period`
5. See results in group `Calculated Diffusivity`


### Background

Tidal method is used to calculate aquifer's diffusivity based on model of [Ferris 1951][url:ferris]. An assumption of a single tidal constituent is implied. See module `lib.functions.ferris1951`

### Input terminals
- ***tlag:*** *\<datetime.datetime.timedelta\> object* - time lag value (can be calculated with [Time Lag][url:tlag] node).
- ***E:*** *\<float\>* - tidal efficiency factor (can be calculated with [Tidal Efficiency][url:E] node).

### Output terminals
- ***D (tlag):*** *\<float\>* - value of diffusivity in [m**2/s] calculated from time lag.
- ***D (E):*** *\<float\>* - value of diffusivity in [m**2/s] calculated from tidal efficiency.

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Distance*             | SpinBox          |   Distance from the observation well to the shoreline.                                                                                                                                                                                                                                                                                                               |
| *Tide Period*             | SpinBox          |   Period of the governing tide (e.g. 12.42 hours).                                                                                                                                                                                                                                                                                                               |
| ***Tidal Efficiency Params***             |    Group       |                                                                                                                                                                                                                                                                                                                  
| *Tidal Efficiency*             | SpinBox          |  Value of the tidal efficiency factor.
| *Set \`E\` manually*             | CheckBox          |  If checked - will read value from parameter `Tidal Efficiency`, if not - will use value from terminal `E`.
| ***Time Lag Params***             |    Group       |  
| *Time Lag*             | SpinBox          |  Value of the time lag.
| *Set \`tlag\` manually*             | CheckBox          |  If checked - will read value from parameter `Time Lag`, if not - will use value from terminal `tlag`.
| ***Calculated Diffusivity***             |    Group       |
| *Diffusivity (E)*             | Read Only          |  Calculated value of the aquifer's diffusivity in \[m**2/s\](based on tidal efficiency).
| *Diffusivity (tlag)*             | Read Only          |  Calculated value of the aquifer's diffusivity in \[m**2/s\](based on time lag).     


[url:erskine]: <https://scholar.google.com/scholar?
[url:ferris]: <https://scholar.google.com/scholar?q=Cyclic+fluctuations+of+water+level+as+a+basis+for+determining+aquifer+transmissibility&btnG=&hl=en&as_sdt=0%2C5>
[url:E]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Tidal-Efficiency>
[url:tlag]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Time-Lag>
[node: Detect Peaks]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-Detect-Peaks>