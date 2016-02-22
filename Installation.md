1. [Requirements](#requirements)
2. [Installation](#installation)

-----

## Requirements

Before installing the PyGWA make sure, that all of the mentioned below dependencies are successfully installed.

**You may follow step-by-step instructions for [SUSE][Installation SUSE Linux] and [UBUNTU][Installation Ubuntu] Linux.**

- Program is known to run on Linux
- [Python 2.7][python2]
- py: [PyQt 5][pyqt5] (5.5)
- py: [pyqtgraph][pyqtgraph]
    - version: branch *devel*, commit *fd7644345883d1a5d484c3fe4abcbf06f5c3c3b0*
- py: [pandas][pandas] (>= 0.17.0)
- py: [matplotlib][mpl] (>= 1.5.0)
- py: [openpyxl][openpyxl] (1.8.6, not older!)
- py: [xlwt][xlwt]


## Installation

No specific installation is needed for PyGWA. Make sure all required dependencies are fulfilled, then download the [source-code][pygwa_source] from GitHub repo and place it anywhere on your machine. Now you may launch the tool by executing *pygwa.py* file.

Alternatively you want to use console:
```sh
$ git clone https://github.com/cdd1969/pygwa.git pygwa
$ cd pygwa
$ python pygwa.py
```



[pygwa_source]: <https://github.com/cdd1969/pygwa/tree/master>
[python2]: <https://www.python.org/downloads/>
[qt5]: <http://www.qt.io/download/>
[pyqt5]: <https://riverbankcomputing.com/software/pyqt/download5>
[pandas]: <http://pandas.pydata.org/>
[mpl]: <http://matplotlib.org/>
[openpyxl]: <https://openpyxl.readthedocs.org/en/default/changes.html#id181>
[xlwt]: <https://pypi.python.org/pypi/xlwt>
[pyqtgraph]: <http://www.pyqtgraph.org/>