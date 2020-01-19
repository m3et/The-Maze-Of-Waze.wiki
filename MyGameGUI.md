This class represents the game, and graphical user interface.

* ### Reffereal to problems in class implementation:
* **Control over 3 robots** 
* **Based on a greedy algorithm**
* **Robot might get stuck**

### Parameters:
* **width, height** - screen parameters.
* **rangeX, rangeY** - range of node in game.
* **graph** - the graph in the game.
* **gameLogic** -
* **game** - the game game_service
* **level** - the level we are playing.
* **gameLayout** - Buffer for the graph.
* **LinkedList<Fruit> fruits,  LinkedList<Robot> robots** - LinkList for the robots and fruits in the game.

### Constructor:
* **MyGameGUI()** - initialize a new MyGameGUI from data.
* **initGUI()** - INIT the screen with all menu's and parameters.

### Methods:
* **moveRobots()** - moves each of the robots along the edge, in case the robot is on a node the next destination (next edge) is chosen (randomly).
* **nextNodeClicked(int src)** - returns the user choosein the node to move the robot to in the manually game.
* **longToStr(long time)** - return the time in a String format
* **paint(Graphics g)** - paint the graph.
* **paintComponent(Graphics g)** - paint a representation of a graph
* **askForLevel()** - returns the number of chosen level to play
* **askForPlayType()** - returns true if chosen to play manually and false if chosen to play automatic
* **addRobots()** - ask for number of Robots in game and added them to the server manually 
* **addRobotsAuto()** - ask for number of Robots in game and added them to the server using best positioning
* **getFruits(), getRobots()** - get list of Fruits and Robots in game from server in JSON format and construct.
* **getMap** - returns path to map Image in utils
* **getGrade() - returns the current grade in server
* **rescale(double data, double r_min, double r_max, double t_min, double t_max)**- scale a coordinate by given parameters.
* **rescaleX(double x), rescaleY(double y)** - resolution of x/y with screen setting
* **setRangeY()** - set the RangeY of the graph Range[minY,maxY]
* **actionPerformed(ActionEvent e) {
* **mouseClicked(MouseEvent e)** - avaliable on manual mode, for choosing to robot to be moved.
* **mouseEntered(MouseEvent e), mouseExited(MouseEvent e), mouseReleased(MouseEvent e)** - mouse methodes.