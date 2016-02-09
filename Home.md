1. [What is PyGWA?](#what-is-pygwa)
2. [What is PyGWA For?](#what-is-pygwa-for)
3. [What Design Principles Underlie PyGWA?](#what-design-principles-underlie-pygwa)
4. [How Does PyGWA Accomplish Its Goals?](#how-does-pygwa-accomplish-its-goals)

-----

## What is PyGWA?

PyGWA is a python-application that targets several problems in tidal-influenced groundwater hydrograph analysis. PyGWA is based on the PyQtGraph library. The name PyGWA is an acronym for _**Py**thon **G**round**w**ater Hydrograph **A**nalizer_.

## What is PyGWA For?

PyGWA was designed to solve some specific [problems](#probs), but it can be easily extended with simple python scripts to meet user needs.

#### Problems that PyGWA can handle <a name="probs"></a>
- determination of the Tidal Efficiency
- determination of the Timelag
- determination of the aquifer Diffusivity
- determination of the mean hydraulic gradient


## What Design Principles Underlie PyGWA?

PyGWA has the "node-flowchart" design concept. This means that the  workflow is organised in a way that the whole problem is broken into smaller sub-problems. To solve a problem, user creates a flowchart, where each of flowchart-nodes is responsible for one particular sub-problem. This brings additional modularity and transparency to the workflow. 

#### Flowchart-node classification
- **Input nodes**. Have only output terminal(-s) and cannot receive any data from other nodes.
- **Process nodes**. Have both input and output terminals and can both receive and transmit the data.
- **Output nodes**. Have only input terminal(-s) and cannot transmit any data further.

For example the task "determine the mean hydraulic gradient in tidal-influenced aquifer" may have following solution algorithm:

![demo_flowchart_process](https://cloud.githubusercontent.com/assets/14345411/12902881/1caa36ce-cec4-11e5-83d0-42323ad326af.png)

## How Does PyGWA Accomplish Its Goals?

Each of flowchart-nodes has a back- and front-end. Front-end relies on the PyQtGraph and is responsible for the node-GUI and data transmission. Back-end is the core python script that processes data.

User provides a data-input node and a processing node. When two nodes are connected, the data-flow occurs from the output terminal of one node to the input terminal of the other node. At the moment when the 2nd node receives data, it activates the processing script (back-end) and places the processed result to it's output terminal.

#### Typical workflow will include:
- add flowchart-nodes (input, process, output)
- set data flow between nodes by connecting them
- adjust nodes controls
