This class represents a game scenario of the game.

* ### Reffereal to problems in class implementation:
* **Control over 3 robots** 
* **Based on a greedy algorithm**
* **Robot might get stuck**
* **The highest level we reached in front of the class: 11**

### Parameters: 
* **game** - the game 
* **level** -the level of the game.
* **graph** - the graph of the game.
* **robots, fruits** -  List for the robots and fruits in the game.
* **Manuel** - 
* **manualDrive** -
* **autoDrive** -
* **kml** -
* **lastPressed** -
* **movesNum** -

### Constructor:
* **PlayGround(int level, boolean bool)** - initialize a new PlayGround from data.

### Methods:
* **moveRobots()** - moves each of the robots along the edge, in case the robot is on a node the next destination (next edge) is chosen (randomly).
* **addRobots()** - returns the number of Robots in game and added them to the server manually.
* **addRobotsAuto()** - returns the number of Robots in game and added them to the server using best positioning.
* **getFruits()** - returns a list of Fruits in game.
* **getRobots()** - returns a list of Robots in game.
* **getGrade()** - returns the current grade in server.
* **getMap()** - returns path to map Image in utils.
* **startGame()** -
* **isRunning()** -
* **stopGame()**  
* **timeToEndStr()** -
* **getLevel()** - returns the string level of the level.
* **lastPressed(Point3D point)** -
* **getMoveNumber()**