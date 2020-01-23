This is where most of the fun is.

We decided to make GameAuto handle automated play while having StdDraw handle the manual aspect of the game.
From GameAuto the game starts and also asks the player which mods he prefers.

On the choice of Automated play the GameAuto uses a variety of methods to give each independent robot an indication on where is the closest fruit and from which node must it go to in order to "eat it". The Robot takes one step to another node and repeats the process until reaching it's yummy reward.
The same method of getShortestPath from the last project is used to achieve this goal.