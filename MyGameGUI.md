MyGameGui class handles the basic graphic representation of the game for both the manual and automated mods which also extends Thread for the GUI animation of robots and fruits.

At start it creates uses a init method to create all the edges and nodes from the JSON ready levels, put them in a graph, and later draw them.

