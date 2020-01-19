This class represents the methods for the automatic game.

ֿֿֿ### Parameters:
* **graph** - the graph in the game.
* **algo** - the algorithm graph in the game.

### Constructor:
* **GameLogic(DGraph graph,String graphStr)** - initialize a new Fruit from data.

### Methods:
* **getStartingPoint(LinkedList<Fruit> fruits)** - returns a list of src nodes of the edges fruits is on.
* **closestFruit(LinkedList<Fruit> fruits, int src)** - the valuable/closest Fruit in graph.
* **NextNode(LinkedList<Fruit> fruits, int src)** - returns the src of the next node to move to robot on the automatic game.
* **findEdge(Point3D p, int type)** - returns the corresponding edge, which the fruit are on.
* **setEdgedToFruits(LinkedList<Fruit> fruits)** - set the list of fruit in game to a current edge.