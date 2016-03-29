# Node: FFT
Generate an equation of a multi-harmonic sinusoidal signal based on the Fast Fourier Transformations.

---

### Basic Usage
1. Pass table into node's terminal `In`
2. Select column with datetime in `Datetime`
3. Select column with data of the signal of interest in `Signal`
4. In `Number of Harmonics` set the number of harmonics of a signal, which equation will be generated
5. Visualize results by clicking `Plot` button

### Background
...

### Input terminals
- ***In:*** *\<pandas.DataFrame\> object* - table with the hydrograph data

### Output terminals
- ***f(t):*** *\<function\> object* - a generated equation is wrapped into function y=f(t), that accepts time value (in seconds) as argument. This function `f` can be generated as `f = eval(code)` where `code` is the text in parameter `Generated Equation`. This function can be used directly with node [PythonEval][url:eval]
- ***params:*** *\<pandas.DataFrame\> object* - table with the equation parameters

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Signal*             | ComboBox          |   Column name with hydrograph data in a table in terminal `In`.                                                                                                                                                                                                                                                                                                                  |
| *Datetime*             | ComboBox          |   Column name with datetime data in a table in terminal `In`.                                                                                                                                                                                                                                                                                                                  |
| *Number of Harmonics*             | SpinBox          |   Integer, number of most powerful harmonics that will be used to generate an equation of a passed signal.                                                                                                                                                                                                                                                                                                                  |
| *Slice Datetime*             | Checkbox          |   Toggle this to perform FFT only with some specific part (determined by region [`Datetime Start`:`Datetime Stop`]) of the signal. If not checked - FFT is performed with all signal.                                                                                                                                                                                                                                                                                                                  |
| *Datetime Start*             | LineEdit          |  Is used only if `Slice Datetime` is checked! Left value (start) of the slice region.                                                                                                                                                                                                                                                                                                                |
| *Datetime Stop*             | LineEdit          |  Is used only if `Slice Datetime` is checked! Right value (stop) of the slice region.                                                                                                                                                                                                                                                                                                                |
| *Generated Equation*             | TextBox          |   This is the result of the FFT analysis: a python code with the generated equation of the passed signal (it is possible to copy code to clipboard)                                                                                                                                                                                                                                                                                                                  |
| *Plot*             | PushButton          |   Visualize results. Upper subplot shows FFT (with y-axis already changed to amplitude values) and the bottom subplot shows original signal, signal created with the generated equation and residuals.                                                                                                                                                                                                                                                                                                                  |

[url:eval]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-PythonEval>
[url:serfes]: <https://scholar.google.com/scholar?q=Determining+the+mean+hydraulic+gradient+of+ground+water+affected+by+tidal+fluctuations&btnG=&hl=en&as_sdt=0%2C5>