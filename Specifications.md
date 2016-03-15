# Motivation
C# group prject @ [He-Arc Ingéniérie](http://www.he-arc.ch/ingenierie/bachelor-developpement-logiciel-et-multimedia)

# Objectif
Our goal is to build a Real Time Strategy (RTS) game, reduced to it's minimum principles. The game will be based on nodes producing ressources, and links between the nodes to move units.
* Node-link model
When a node belongs to a player, it can generate ressources to this players that he can convert to units or other items/technology.
* Units based on a specific node can be moved to other nodes if they are conneced through links.
* When opposite units meet, they cancel themselves out and disapear from the game, based on their weigth.
* A node changes it's ownership when it's unit quantity, belonging to one player, is exeeded with the entrant units of an opposite player.
