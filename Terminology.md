This page will give a brief overview of the terminology that is going to be used throughout the documentation.

1. [Node](#node)
2. [Node Connections](#node-connections)
3. [Flowchart](#flowchart)

## Node

<a href="https://cloud.githubusercontent.com/assets/14345411/13012933/a5836db2-d1ad-11e5-9ec3-b07893241839.png"><img align="right" src="https://cloud.githubusercontent.com/assets/14345411/13012933/a5836db2-d1ad-11e5-9ec3-b07893241839.png" width="50%" ></a>
A ***Node*** is an object which is responsible for solving some task. A node include a graphical representation (what we see on the screen) and the solving routine (which does the job behind the scenes). The typical node usually consist of:
* Input Terminal(-s)
* Controls User Interface
* Main Processing Script
* Output Terminal(-s)


The ***Input Terminal*** receives data from other node. Then the data is passed to a ***Control Unit***, which has a User Interface. There user can interact with data (e.g. choose data-columns from a passed table) and set additional parameters (e.g. define the color of the curve). Then the data plus parameters defined in the control units are passed to the ***Main Processing Script***, where all computations are done. Finally the result is placed into the ***Output Terminal***. A node may have more then one input/output terminals.

Sometimes the main processing script will be referred as a ***node's back-end***, and everything else - as a ***node's front end***

## Node Connections
<a href="https://cloud.githubusercontent.com/assets/14345411/13012848/4cc07bca-d1ad-11e5-99c1-9a9cb8fcce03.png"><img align="right" src="https://cloud.githubusercontent.com/assets/14345411/13012848/4cc07bca-d1ad-11e5-99c1-9a9cb8fcce03.png" width="60%" ></a>
The scheme below shows the typical node-to-node interaction and defines the ***Connection*** term. The connection allows data to flow between the nodes. It is important that the data-flow always occurs in the direction from an ***Output Terminal*** of one node to an ***Input Terminal*** of another node. The number of connection from one terminal is not limited (e.g. a node can be connected with 5 other nodes).

The scheme also defines three types of the node: ***input node***, ***processing node***, ***output node***.

- ***Input nodes***. Have only output terminal(-s) and cannot receive any data from other nodes.
- ***Processing nodes***. Have both input and output terminals and can both receive and transmit the data.
- ***Output nodes***. Have only input terminal(-s) and cannot transmit any data further.


## Flowchart

A ***Flowchart*** here is a set of nodes, their controls and connections between them.