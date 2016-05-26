# Format

Les maps sont au format XML.

# Modèle

Le fichier XML depuis la balise racine:

    <root maxplayer="" name="" >
      <nodes>
        <node .../>
        <node .../>
        <mana .../>
        ...
      <nodes>
      <links>
        <link .../>
        <link .../>
        ...
      </links>      
    </root>

Les nœuds capturables:

    <node type="" spawn="" posx="" posy="" id="" maxcapacity="" initialcapacity="" />

Les liens entre les noeuds:

    <link type="" startid="" endid="" />

Les noeuds de mana:

    <mana posx="" posy="" radius="" />