# Node: PythonEval
This is an extremely powerful node, which allows to process data with custom python scripts within **pygwa** environment. It has a simple code-editor with python syntax highlighting.

---

### Basic Usage
1. Create necessary amount of input/output terminals (click with Right-Mouse-Button on a node within the flowchart canvas and select *add input*/*add output*).
2. Connect input data to terminals.
3. Access the data in terminals with following expression within node's UI code-editor: `args['input']` (where `input` is the name of the input terminal).
4. Write (or paste) script into code-editor.
5. Pass desired values into output terminals with following expression: `return {'output': VALUE}` (where `output` is the name of the output terminal and `VALUE` is whatever you want to return)

**NOTE:** these functions can be of a great assistance [DataFrame.eval()][url:eval], [DataFrame.query()][url:query]

### Background
This node has been taken from original pyqtgraph library and pumped with syntax highlightning. Here is the original doc-string:
> Return the output of a string evaluated/executed by the python interpreter. The string may be either an expression or a python script, and inputs are accessed as the name of the terminal. For expressions, a single value may be evaluated for a single output, or a dict for multiple outputs. For a script, the text will be executed as the body of a function.


### Input terminals
- ***input:*** *anything*
- *add new terminal from context menu with RMB*

### Output terminals
- ***output:*** *anything*
- *add new terminal from context menu with RMB*

### UI description
A context menu is available with Right-Mouse-Click on a node within flowchart canvas

[url:eval]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.eval.html#pandas.eval>
[url:query]: <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.query.html#pandas.DataFrame.query>