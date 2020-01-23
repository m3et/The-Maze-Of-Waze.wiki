This class represents the game, and graphical user interface.

### Parameters:
* **width, height** - screen parameters.
* **rangeX, rangeY** - range of node in game.
* **gameLayout** - Buffer for the graph.

### Constructor:
* **MyGameGUI()** - initialize a new MyGameGUI from data.
* **initGUI()** - INIT the screen with all menu's and parameters.

### Methods:
* **askForLogin** - return the Id number of the player
* **run** - 
* **paint** -
* **paint(Graphics g)** - paint the graph.
* **paintComponent(Graphics g)** - paint a representation of a graph.
* **askForLevel()** - returns the number of chosen level to play.
* **askForPlayType()** - returns true if chosen to play manually and false if chosen to play automatic.
* **endGame** - show the grade in a gui message.
* **rescale(double data, double r_min, double r_max, double t_min, double t_max)**- scale a coordinate by given parameters.
* **rescaleX(double x), rescaleY(double y)** - resolution of x/y with screen setting
* **setRangeY()** - set the RangeY of the graph Range[minY,maxY]
* **mouseClicked(MouseEvent e)** - avaliable on manual mode, for choosing to robot to be moved.
* **mouseEntered(MouseEvent e), mouseExited(MouseEvent e), mouseReleased(MouseEvent e)** - mouse methodes.