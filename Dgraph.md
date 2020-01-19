This interface represents a directional weighted graph.
The interface has a road-system or communication network in mind - and support a large number of nodes (over 100,000).
The implementation is based on an two Hash Map:
1. Hash Map representing the node ID and the node
2. Hash Map representing the node ID of src which point to another Hash Map of node ID of dest and Edge


 __**Such Graph has the following functionality:**__

**1. Constructor:**

* 1.1 DGraph() -  empty constructor;

* 1.2 DGraph(Collection<node_data> nodes) - construct a graph with a collection of nodes;


**2. Method on graph:**

* 2.1 getNode(int key) - Return the node associated with the key

* 2.2 edge_data getEdge(int src, int dest) - Return the edge associated with the source and destination nodes

* 2.3 void addNode(node_data n) - Add the node to the graph

* 2.4 void connect(int src, int dest, double w) - Creat an edge and add to graph

* 2.5 Collection<node_data> getV() - return a collation over nodes in graph

* 2.6 Collection<edge_data> getE(int node_id) -a collation over edges in graph by src

* 2.7 node_data removeNode(int key) - deleted node_data

* 2.8 edge_data removeEdge(int src, int dest) - return the deleted edge from graph and remove  it from the graph
