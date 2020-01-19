In the class Graph_Algo we use:

### Parameters:
- **algo:** this graph.
- **d:** graph for calculating distances.
- **pi:** hashMap of Integer and Queue of Integer.

### Constructors:
- **Graph_Algo:** empty graph.
- **Graph_Algo(graph graph_1):** initialize new Graph Algo from graph.


### Methods:
- **graph getGraph():** get the graph.
- **init(graph g):** initialize the graph with the given graph in the parameter
- **init(String file_name):** init graph from file.
- **save(String file_name):** save graph to file.
- **isConnected():** returns if the graph is connected, if every node can get to every other node.
- **shortestPathDist(int src, int dest):** returns the length of the shortest path between src to dest.
- **shortestPath(int src, int dest):**  returns list of the nodes to pass in the shortest path from src to dest.
- **TSP(List targets):** give a targets list where to we must visite, and returns list of nodes in the path.
we call Dijakstra n times, where n is the number of targets. Dijakstra complexity is O(v^2), hence our tsp is in O(v^3) (Polynomial).
- **copy():** returns the deep copy of the graph.