This class create 24 KML files(only from automatic game).\
this files can be loaded to Google Earth and view the game course in a specific level.

### Parameters:
* **level** - the level number of the game.
* **w** - the of StringBuilder the game info.

### Constructor:
* **KML_Logger()** - empty constructor.
* **KML_Logger(int level_game)** - initialize the objects and start the KML file.

### Methods:
* **StartKML()** - Sets a mark the all objects of the game to KML file
* **PlaceMark(String id, Point3D location)** - Function to add placemark wof the object with type and location.
* **EndAndSave_KML()** - return string of the info kml file after KML file closed and saved on data folder