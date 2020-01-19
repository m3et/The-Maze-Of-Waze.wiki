Node

This interface represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.

Such Class has the following functionality:

1. constructor:

1.1 Node(int key, Point3D location, double weight, int tag) - construct a Node from data

1.2 Node(int key, Point3D location, double weight) - construct a Node from data

1.3 Node(node_data other) - Deep copy semantics of a Node

2. Method:

2.1 int getKey() - return the key of node

2.2 Point3D getLocation() - return location of node in from of Point3D

2.3 void setLocation(Point3D p) - set p to new location (position) of this node.

2.4 double getWeight() - return the weight of node

2.5 void setWeight(double w) - Allows changing this node's weight.

2.6 String getInfo() - return the remark associated with this node

2.7 void setInfo(String s) - Allows changing the remark (meta data) associated with this node

2.8 int getTag() - return the node tag value

2.9 void setTag(int t) - t is the new value of the tag