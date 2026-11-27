# Flooding and Sink Communication in a Random Network (OMNeT++)

A simulation for the **Distributed Network-Centric Systems** course, written in **C++** with
the **OMNeT++** discrete-event simulator. The project builds a random wireless-style network,
floods it from one node to test whether it is connected, and then lets the nodes send
packets to a sink node. A metrics module collects the results in a file.

> Some parts of the code were provided by the course instructor.

![OMNeT++](https://img.shields.io/badge/OMNeT%2B%2B-5.4.1-blue)
![C++](https://img.shields.io/badge/C%2B%2B-simulation-00599C?logo=cplusplus&logoColor=white)
![Status](https://img.shields.io/badge/status-coursework-lightgrey)

## Table of Contents

- [Overview](#overview)
- [Technologies](#technologies)
- [Repository Structure](#repository-structure)
- [How It Works](#how-it-works)
- [Parameters](#parameters)
- [Getting Started](#getting-started)
- [Output](#output)
- [Known Issues](#known-issues)
- [Author](#author)

## Overview

The network consists of **100 nodes** placed at random positions in the unit square. Two
nodes are linked when their distance is smaller than a radius `rc`. The simulation then
runs in three stages:

1. **Flooding.** An initiator node starts sending packets to its neighbours, and the neighbours forward them to their own neighbours, until every reachable node has been visited.
2. **Sink announcement.** A sink node announces itself to its neighbours. The nodes that receive the announcement send a packet towards the sink, each with probability `l`.
3. **Metrics.** A separate metrics module checks which nodes were visited, counts messages and writes the final results to a file.

## Technologies

- **C++** and **NED** (the OMNeT++ network description language)
- **[OMNeT++](https://omnetpp.org/)** 5.4.1 (the version the project was built with)
- A C++ compiler supported by OMNeT++ (the build files come from a Windows machine using clang)

## Repository Structure

```
.
├── assigment_des.ned     # Network: 100 randomly placed nodes, links by distance, metrics module
├── node.ned              # Node module: gates and parameters
├── node.h / node.cc      # Node behaviour: flooding and sending packets to the sink
├── metrics_node.ned      # Metrics module: parameters
├── metrics_node.h / .cc  # Metrics module: starts the flooding, checks the result, writes the output file
├── omnetpp.ini           # Simulation configuration and parameter study
└── Makefile              # Generated with: opp_makemake -f --deep -O out -I.
```

## How It Works

**Network (`assigment_des.ned`).** Each of the `nodes_des` nodes gets random `xPos` and
`yPos` coordinates in `[0, 1]`. Two nodes are connected with a bidirectional link if the
Euclidean distance between them is below `rc`.

**Stage 1 – flooding (`Node`).**
At time 0.1 s the metrics module sends a `floodNodes` message directly to `node[0]`, the
initiator. A node that receives it for the first time marks itself as visited and forwards a
copy through all its gates. Later copies are ignored. At 100 s the metrics module asks every node
whether it was visited. If at least one node was not, the network is not connected.

**Stage 2 – sink (`Node`).**
The metrics module sends an `Im sink` message to the sink node (`node[sinkindex]`). The sink
forwards it to its neighbours. A node that receives it sends a `Hey sink` packet towards the
sink with probability `l`.

**Stage 3 – metrics (`Metrics_node`).**
At the end of the run, `finish()` writes whether the network was connected to the simulation
log, and appends the distance of each node to the sink and the message counter to
`euclidian_distance.txt`.

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `nodes_des` | 100 | Number of nodes |
| `rc` | 1.0 | Connection radius: two nodes are linked if their distance is below it |
| `sinkindex` | 1 | Index of the sink node |
| `l` | 1.0 | Probability that a node sends a packet to the sink |
| `connection_node` | 0.7 | Declared in the network, swept in `omnetpp.ini` (see [Known Issues](#known-issues)) |

`omnetpp.ini` runs a **parameter study**: `connection_node` takes the values 0.1 to 0.2 in
steps of 0.01 and 0.3 to 1.0 in steps of 0.1, which gives **19 runs**, all with seed set 0.

## Getting Started

### Prerequisites

- [OMNeT++](https://omnetpp.org/download/) 5.4.1 (newer versions may need small changes)

### Run from the OMNeT++ IDE

1. **File → Import → Existing Projects into Workspace** and select this folder.
2. Build the project (**Project → Build All**).
3. Right-click `omnetpp.ini` and choose **Run As → OMNeT++ Simulation**, then select a run.

### Run from the command line

```bash
opp_makemake -f --deep -O out -I.
make
./Destributed_network_centric_systems_assigment -u Cmdenv -c General -r 0..18
```

On Windows, use the `mingwenv` shell that comes with OMNeT++.

## Output

Each run appends to **`euclidian_distance.txt`** in the working directory. For every node
except the sink it writes two lines: the distance to the sink and the number of messages
counted by the metrics module. The connected / not connected verdict for each run is printed
in the simulation log.

## Known Issues

This is student coursework, and a code review found problems that affect the results:

- **`connection_node` has no effect.** The links are built from `rc`, but `omnetpp.ini` sweeps `connection_node`, so all 19 runs probably use the same topology. Sweeping `rc` is most likely what was intended.
- **Distances are not Euclidean distances.** `euclidian_distance` subtracts pointers to the node objects instead of using the coordinates, so the values in `euclidian_distance.txt` are meaningless. The `xPos` and `yPos` values are also protected members of `Node`, so they need getter methods.
- **Uninitialised variables.** In `Metrics_node::initialize`, `NetCon` and `counter_msg` are declared again as local variables, so the class members stay uninitialised. `seednum` is never read from its parameter.
- **`Hey sink` goes through the wrong gate.** It is sent through the gate whose number equals `sinkindex`, which is not necessarily the link to the sink. Nobody handles or deletes these messages afterwards.
- **Memory leak.** Duplicate `floodNodes` messages are never deleted, because `delete msg` is inside the `if (!visit)` branch.
- **Build files are in the repository.** The `.o` and `.d` files and the `out/` folder are generated and should not be committed. Add them to `.gitignore`.

## Author

**Giannis Stamoulakatos** – [@giannistamoulakatos](https://github.com/giannistamoulakatos)

The source files carry the GNU LGPL v3 header of the OMNeT++ project template.
