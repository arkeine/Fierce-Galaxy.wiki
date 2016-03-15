# Information

Les trames de communication du chat listé ci-dessous sont à encapsuler dans les trames de l'authentification destinées au sous-commande.[Voir ici.](https://github.com/arkeine/Fierce-Galaxy/wiki/Protocole-de-communication#autres-commandes)


# Protocole

## Listage des maps

Le client demande au serveur la liste des maps disponibles

1. C->S "MAP**:**LIST"
1. S->C "MAP**:**LIST**:**_liste des map_"

La liste des maps répond au format suivant:

- \<map_1\>\<map_2\>\<map_3\>

Le format des maps est détaillé plus bas


## Envoi map personnalisée

Le client envoi une map personnalisé au serveur. Ensuite le serveur la diffuse à tous les clients

1. C->S "<MAP**:**CUSTOM**:**_description map_>"
1. S->C* "<MAP**:**CUSTOM**:**_description map_"

Le format de la description des maps est détaillé plus bas


## Choisir map

Le client propriétaire du salon selectionne une map (existante). Ensuite le serveur la diffuse à tous les clients

1. C->S "MAP**:**SET**:**_nom de la map_"
1. S->C* "<MAP**:**SET**:**_description map_"

Le format de la description des maps est détaillé plus bas


## Renvoyer un joueur

Le client propriétaire du salon renvois un joueur. Le joueur est bani du salon.

1. C->S "MAP**:**KICK**:**_pseudo_"


## Définir le nombre maximal de joueur

Le client propriétaire du salon défini le nombre de joueurs maximum

1. C->S "MAP**:**MAXPLAYER**:**_nombre de joueur maximum_"


## Démarrage de la partie

Le client propriétaire du salon démarre la partie quand tout les joueurs sont pret

1. C->S "MAP**:**START"


### Selection de couleur

Le client défini la couleur de son camps

1. C->S "MAP**:**COLOR**:**_couleur du camp_"

La couleur du camp peut avoir les valeurs suivantes:

- blue
- green

// TODO mettre plus de couleur


### Selection de spawn

Le client défini l'emplacement de départ de son camps

1. C->S "MAP**:**SPAWN**:**_identifiant du noeud de départ_"

L'identifiant du noeud de départ est fourni via la description de la map


### Changement de status

Le client indique qu'il est prêt à commencer la partie

1. C->S "MAP**:**READY**:**_etat_"

La variable état peut avoir les valeur suivante :
- yes
- no


# Format des maps

- \<nom_map**:**description_map**:**nb_joueur_max\>

//TODO voir pour ajouter une image et coordonnés des points de spawn
