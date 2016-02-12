This page will give a brief overview of the terminology that is going to be used throughout the documentation.

## Node

<a href="https://cloud.githubusercontent.com/assets/14345411/13012933/a5836db2-d1ad-11e5-9ec3-b07893241839.png"><img align="right" src="https://cloud.githubusercontent.com/assets/14345411/13012933/a5836db2-d1ad-11e5-9ec3-b07893241839.png" width="50%" ></a>
The typical node usually (some nodes do lack input or output terminals) consist of:
* Input Terminal(-s)
* Controls User Interface
* Main Processing Script
* Output Terminal(-s)


The input terminal receives data from other node. Then the data is passed to a control unit, which has an User Interface. There user can interact with data (e.g. choose data-columns from a passed table) and set additional parameters (e.g. define the color of the curve). Then the data plus parameters defined in the control units are passed to the Main Processing Script, where all computations are done. Finally the result is placed into the output terminal.

## Node Connections

The scheme below shows the typical node-to-node interaction and defines following terms: ***Connection***, ***Input Terminal***, ***Output Terminal***. It is important that the data-flow always occurs in the direction from an output terminal of one node to an input terminal of another node.

<a href="https://cloud.githubusercontent.com/assets/14345411/13012848/4cc07bca-d1ad-11e5-99c1-9a9cb8fcce03.png"><img src="https://cloud.githubusercontent.com/assets/14345411/13012848/4cc07bca-d1ad-11e5-99c1-9a9cb8fcce03.png" width="50%" ></a>