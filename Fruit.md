This class represents a fruit initialized from the game server 

### Parameters:
* **location** - the location of the fruit
* **value** - the value in game of the fruit
* **edge** - the edge the fruit is on
* **type** - the type of the fruit [-1,Banana][1,Apple]
* **img** - the icon of the fruit

### Constructors:
* **Fruit(Point3D location, int type, double value)** - initialize a new Fruit from data
* **Fruit(String jsonSTR)** - initialize new Fruit from JSON.

### Methods:
* **setEdge(edge_data edge)** -  set edge to this fruit.
* **getLocation()** - returns the position of the fruit on the graph.
* **getValue()** - returns the value of the fruit.
* **getType()** - returns the type of the fruit.
* **getImg()** - returns the icon of the fruit.
* **getEdge()** - returns the edge which this fruit is on.
* **toJSON()** -  returns a JSON String representing the fruit
* **compare(Fruit anotherFruit)** - comperator Fruits