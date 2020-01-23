KML_Logger class is responsible for converting whatever current data is available into a KML format which can later be accessed and viewed via map programs such as GoogleEarth.

This class extends Thread class as to allow real time action when the game is activated in any mod.

The class operates by way of dividing the objects (Placemark) into multiple occurrences:
1. Adding node
2. Adding edge
3. Adding robot
4. Adding fruit

When the game runs it activates the run method of KML_Logger which in turn begins by adding all the nodes and edges into the KML data.
Next up in real time, it makes a "snapshot" of all mobile items (robots and fruits) thus adding more and more KML data but each with a different "time stamp".

At the end when all is done, the KML data gets written into a KML file which is ready to be used.

http://maps.google.com/mapfiles/kml/paddle/red-stars.png Represents fruit of type apple

http://maps.google.com/mapfiles/kml/paddle/ylw-stars.png Represents fruit of type Banana

http://maps.google.com/mapfiles/kml/shapes/webcam.png Represents Robot

The edges and nodes are fairly obvious. 