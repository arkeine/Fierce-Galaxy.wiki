
### Listage des salons

Le client demande au serveur la liste des salons ouvert

1. C->S "<ROOM:LIST>"
1. S->C "<ROOM:LIST:_liste des salons_>"

La liste des salons répond au format suivant:

- <salon_1><salon_2><salon_3>

Les salons répondent au format suivant:

- <identifiant_salon:nom_salon:nb_joueur_max:nb_joueurs_actuel:map_actuelle>



### Creation d'un nouveau salon

Le client demande au serveur la creation d'un salon

1. C->S "<ROOM:NEW>"g
1. S->C "<ROOM:NEW:_identifiant salon_"

L'identifiant du salon est un nombre entier



### Suppression d'un salon (initialement créé)

Le client demande au serveur la suppression d'un salon qu'il a initialement créé

1. C->S "<ROOM:DELETE:_identifiant salon_>"

L'identifiant du salon est un nombre entier



### Entréé dans un salon

Le client entre dans un salon

1. C->S "<ROOM:JOIN:_identifiant salon_>"

L'identifiant du salon est un nombre entier
