1. [Installation](#installation)
  * [Installation Ubuntu][install_ubuntu]
  * [Installation SUSE][install_suse]
2. [Requirements](#requirements)

-----

PyGWA is known to run on Linux systems. It has been tested with Ubuntu and SUSE versions.**You may follow step-by-step installation instructions for [SUSE][install_suse] and [UBUNTU][install_ubuntu] Linux.**

## Installation

No specific installation is needed for PyGWA. Make sure all required dependencies are fulfilled, then download the [source-code][pygwa_source] from GitHub repo and place it anywhere on your machine. Now you may launch the tool by executing *pygwa.py* file.

**It is recommended to follow instructions for one of the supported systems [Suse][install_suse], [Ubuntu][install_ubuntu]**

If you already fulfilled all dependencies, you may download source code and launch it:
```sh
git clone https://github.com/cdd1969/pygwa.git pygwa
cd pygwa
python pygwa.py
```

## Requirements

PyGWA has a large list of dependencies, including PyQt5 GUI libraries and scientific python packages. A list below gives an overview of requirements.

- Program is known to run on Linux
- [Python 2.7][python2]
- py: [PyQt 5][pyqt5] (5.5)
- py: [pyqtgraph][pyqtgraph]
    - version: branch *devel*, commit *9d64b269d57c84faa00ecd92474ca67eb45e6094*
- py: [scipy][scipy] (>=0.17.0)
- py: [numpy][numpy] (>=1.10.4)
- py: [pandas][pandas] (>= 0.17.0)
- py: [matplotlib][mpl] (>= 1.5.0)
- py: [seaborn][seaborn]
- py: [openpyxl][openpyxl] (1.8.6, not older!)
- py: [xlwt][xlwt]
- py: [python log indenter][logger]

[logger]: <https://github.com/dstrohl/Python_log_indenter>
[scipy]: <http://www.scipy.org/index.html>
[numpy]: <http://www.numpy.org/>
[seaborn]: <http://stanford.edu/~mwaskom/software/seaborn/>
[pygwa_source]: <https://github.com/cdd1969/pygwa/tree/master>
[python2]: <https://www.python.org/downloads/>
[qt5]: <http://www.qt.io/download/>
[pyqt5]: <https://riverbankcomputing.com/software/pyqt/download5>
[pandas]: <http://pandas.pydata.org/>
[mpl]: <http://matplotlib.org/>
[openpyxl]: <https://openpyxl.readthedocs.org/en/default/changes.html#id181>
[xlwt]: <https://pypi.python.org/pypi/xlwt>
[pyqtgraph]: <http://www.pyqtgraph.org/>
[install_ubuntu]: <https://github.com/cdd1969/pygwa/wiki/Installation-Ubuntu-Linux>
[install_suse]: <https://github.com/cdd1969/pygwa/wiki/Installation-SUSE-Linux>