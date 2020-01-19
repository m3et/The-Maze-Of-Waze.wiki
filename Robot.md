This class represents a robot initialized from the game server.

### Parameters:
* **dest** - the dest node of the Robot will move to.
* **src** - the src node of the Robot will the Robot on.
* **pos** - the location of the Robot on the graph.
* **id** - the id of the Robot.
* **value** - the value of the Robot.
* **speed** - the speed of the Robot.
* **img** - the image of the Robot.


### Constructors:
* **Robot()** - empty constructor.
* **Robot(int src, Point3D pos, int id, int dest, double value, double speed)** - initialize new Robot from data.
* **Robot(String jsonSTR** -  initialize new Robot from JSON.

### Methods:
* **toJSON()** -  returns a JSON String representing the Robot.
* **getID()** - returns the ID of the Robot.
* **getLocation()** - returns location of the Robot on the graph.
* **setLocation (Point3D loc)** - the function set the location of the Robot.
* **getValue()** - returns the value of the Robot.
* **setValue(double value)** - the function set the value of the Robot.
* **getSpeed()** - returns the speed of the Robot.
* **getSrcNode()** - the src node of the edge the Robot on.
* **setSrcNode(int src)** - the function set the src of the Robot.
* **getDestNode()** - returns  the dest node of the edge the robot will move to.
* **setDestNode(int dest)** -  the function set the dest of the Robot.
* **getImg()** - returns the icom image of the Robot