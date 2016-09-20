# Welcome to the PyGWA wiki!

Visit [https://github.com/cdd1969/pygwa/wiki](https://github.com/cdd1969/pygwa/wiki) for the newest version of the documentation

---
1. [What is PyGWA?](#what-is-pygwa)
2. [What is PyGWA For?](#what-is-pygwa-for)
3. [What Design Principles Underlie PyGWA?](#what-design-principles-underlie-pygwa)


## What is PyGWA?

PyGWA is a python-application with GUI that aims at solving several problems in an analysis of hydrographs of tidal-influenced groundwater. PyGWA is based on [PyQt5](https://www.riverbankcomputing.com/software/pyqt/download5) and [PyQtGraph](http://www.pyqtgraph.org/) libraries.

## What is PyGWA For?

PyGWA was designed to solve some specific problems (see list below), but it can be easily extended with simple python scripts to meet user needs.

Problems that PyGWA can handle:

- plot so called "overheads"
- determination of the Tidal Efficiency and the Timelag based on the [Erskine 1991 approach][erskine1991]
- determination of the aquifer Diffusivity based on the [Ferris 1952 equations][ferris1952]
- estimation of mean water level based on the [Serfes 1991 approach][serfes1991]
- determination of the mean hydraulic gradient based on the [Devlin 2003 approach][devlin2003]
- generation of the groundwater signal based on different analytical approaches ([Ferris 1952][ferris1952], [Xia et al 2007][xia2007], [Song et al 2007][song2007])
- spectral analysis with Fast Fourier Transformations
- quantitative analysis with histograms
- interpolation of missing data
- peak detection
- data import/export

## What Design Principles Underlie PyGWA?

PyGWA has the "node-flowchart" design concept. This means that the  workflow is organised in a way that the whole problem is broken into smaller sub-problems. To solve a problem, user creates a flowchart, where each of flowchart-nodes is responsible for one particular sub-problem. This brings additional modularity and transparency to the workflow.

For example the task "determine the mean hydraulic gradient in tidal-influenced aquifer" may have following solution algorithm:

![demo_flowchart_process](https://cloud.githubusercontent.com/assets/14345411/12902881/1caa36ce-cec4-11e5-83d0-42323ad326af.png)

Each of flowchart-nodes has a back- and front-end (see [Terminology](https://github.com/cdd1969/pygwa/wiki/Terminology)). Front-end relies on the PyQtGraph and is responsible for the node-GUI and data transmission. Back-end is the core python script that processes data.

User provides a data-input node and a processing node. When two nodes are connected, the data-flow occurs from the output terminal of one node to the input terminal of the other node. At the moment when the 2nd node receives data, it activates the processing script (back-end) and places the processed result to it's output terminal.

Typical workflow will include:

- add flowchart-nodes (input, process, output)
- set data flow between nodes by connecting them
- adjust nodes controls


[ferris1952]: <https://pubs.er.usgs.gov/publication/70133368>
[serfes1991]: <http://info.ngwa.org/GWOL/pdf/912054798.PDF>
[devlin2003]: <https://info.ngwa.org/GWOL/pdf/031576682.pdf>
[erskine1991]: <http://onlinelibrary.wiley.com/doi/10.1111/j.1745-6584.1991.tb00547.x/full>
[xia2007]: <http://www.sciencedirect.com/science/article/pii/S0022169407000662>
[song2007]: <http://www.sciencedirect.com/science/article/pii/S0022169407002399>