# Node: FFT
Generate an equation (with specific number of partial waves) of a signal based on the Fast Fourier Transformations.

---

### Basic Usage
1. Pass table into node's terminal `In`
2. Select column with datetime in `Datetime`
3. Select column with data of the signal of interest in `Signal`
4. In `Number of Waves` set the number of partial waves in the equation that will be generated for the passed signal.
5. Visualize results by clicking `Plot` button

### Background
See module `lib.functions.fourier`

### Input terminals
- ***In:*** *\<pandas.DataFrame\> object* - table with the hydrograph data

### Output terminals
- ***f(t):*** *\<function\> object* - a generated equation is wrapped into function y=f(t), that accepts time value (in seconds) as argument. This function `f` can be generated as `f = eval(code)` where `code` is the text in parameter `Generated Equation`. This function can be used directly with node [PythonEval][url:eval]
- ***params:*** *\<pandas.DataFrame\> object* - table with the equation parameters

### Output
Table in terminal `params` has special format. Each row describes a partial wave with three parameters: amplitude `A`, angular velocity `omega` and phase shift `phi` (columns **"Amplitude [m]", "Angular Velocity [rad/s]" and "Phase shift [rad]"**). So the partial wave `y_i(t)` at row `i` is formed as `y_i(t)=A*cos(omega*t+phi)`. Note that the zero row has only amplitude value (both omega and phi are NaNs), meaning that this is not a partial wave but a constant value. So the final signal `Y(t)` is formed as a superposition of a constant value `y0` and partial waves `y_i`:

``` py
Y(t) = y0 + y_1(t) + y_2(t) + ... + y_n(t)
```
![Explanation of the table `All`](https://cloud.githubusercontent.com/assets/14345411/14106442/6f4526aa-f5b1-11e5-8b79-ab25e8d89f19.png)

### UI description

| **UI Name**             | **UI Type**         | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Signal*             | ComboBox          |   Column name with hydrograph data in a table in terminal `In`.                                                                                                                                                                                                                                                                                                                  |
| *Datetime*             | ComboBox          |   Column name with datetime data in a table in terminal `In`.                                                                                                                                                                                                                                                                                                                  |
| *Number of Waves*             | SpinBox          |   Integer, number of most powerful wave frequencies that will be used to generate an equation of a passed signal.                                                                                                                                                                                                                                                                                                                  |
| *Slice Datetime*             | Checkbox          |   Toggle this to perform FFT only with some specific part (determined by region [`Datetime Start`:`Datetime Stop`]) of the signal. If not checked - FFT is performed with all signal.                                                                                                                                                                                                                                                                                                                  |
| *Datetime Start*             | LineEdit          |  Is used only if `Slice Datetime` is checked! Left value (start) of the slice region.                                                                                                                                                                                                                                                                                                                |
| *Datetime Stop*             | LineEdit          |  Is used only if `Slice Datetime` is checked! Right value (stop) of the slice region.                                                                                                                                                                                                                                                                                                                |
| *Generated Equation*             | TextBox          |   This is the result of the FFT analysis: a python code with the generated equation of the passed signal (it is possible to copy code to clipboard)                                                                                                                                                                                                                                                                                                                  |
| *Plot*             | PushButton          |   Visualize results. Upper subplot shows FFT (with y-axis already changed to amplitude values) and the bottom subplot shows original signal, signal created with the generated equation and residuals.                                                                                                                                                                                                                                                                                                                  |

[url:eval]: <https://github.com/cdd1969/pygwa/wiki/Node%3A-PythonEval>
[url:serfes]: <https://scholar.google.com/scholar?q=Determining+the+mean+hydraulic+gradient+of+ground+water+affected+by+tidal+fluctuations&btnG=&hl=en&as_sdt=0%2C5>