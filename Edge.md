This interface represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.

Such class has the following functionality:

1. constructor:

1.1 Edge(int src, int dest, double weight) - - construct a new Edge from data

1.2 Edge(Edge edge) - construct a new copy from edge

2. Method:

2.1 int getSrc() - return src ID

2.2 int getDest() - int getDest()

2.3 double getWeight() - return weight of the edge

2.4 String getInfo()) - return the remark (meta data) associated with this edge

2.5 String toString() - string of the edge

2.6 int getTag() - return tag of edgen

2.7 void setTag(int t) - t is the new value of the tag