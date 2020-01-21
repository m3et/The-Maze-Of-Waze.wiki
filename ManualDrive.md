This class represents  all the methods be used in  the manual game

### Parameters:
* **graph** - the graph of the game.
* **rangeX, rangeY** - range of node in game.

### Constructor:
* **ManualDrive(DGraph graph)** - initialize a new ManualDrive from data.

### Methods:
* **nextNodeClicked(int src)** - returns the user choosein the node to move the robot to in the manually game.
* **rescale(double data, double r_min, double r_max, double t_min, double t_max)**- scale a coordinate by given parameters.
* **rescaleX(double x), rescaleY(double y)** - resolution of x/y with screen setting.
* **setRangeY()** - returns the RangeY of the graph Range[minY,maxY].