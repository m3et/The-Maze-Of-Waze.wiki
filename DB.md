This class represents the Data-Base.

### Parameters:
* **graph** - the graph in the game.
* **algo** - the algorithm graph in the game.

### Constructor:
* **DB()** - initialize a new Fruit from data.

### Methods:
* **getInfo(int id)** -returns the info of all the levels the player game.
* **printLog()** - simply prints all the games as played by the users (in the database)
* **getKML(int id, int level)** - returns the KML string as stored in the database (userID, level);
* **userStats(int id)** - returns info of the player statistics
* **userStatsLevel(int id, int level)** - calculates player statistics in a Specific stage

### Class:
#### internal_stats: this class hold data of the player in the games
#### internal_user: this class hold data of the player
#### internal_usercomp(Comparator): sort the users