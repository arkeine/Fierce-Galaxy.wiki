# Motivation
C# group prject @ [He-Arc Ingéniérie](http://www.he-arc.ch/ingenierie/bachelor-developpement-logiciel-et-multimedia)

# Objectif
Our goal is to build a Real Time Strategy (RTS) game, reduced to it's minimum principles. The game will be based on nodes producing ressources, and links between the nodes to move units.
* Node-link model
When a node belongs to a player, it can generate ressources to this players that he can convert to units or other items/technology.
* Units based on a specific node, can
Les unités créées dans le nœud peuvent être envoyées vers les nœuds connexes via les
liaisons.
Lorsque des unités de joueurs opposés se rencontrent, elles s’annulent.
Un nœud change d’appartenance quand son nombre d’unité – appartenant à un joueur – est
dépassé par les unités entrantes d’un joueur adverse.

# Notation