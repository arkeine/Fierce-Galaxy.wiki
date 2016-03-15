# Objectif

Décrire le protocole de communication entre le client et le serveur.

# Format des trames

Les trames sont envoyées au format texte entre le client et le serveur.

Dans le document ci-dessous, elles sont encadrées par des guillemets qui ne font pas parti du contenu de la trame. Les paramètres variables de la trame sont indiqués en _itallique_ et doivent être remplacés (par des données décrites en dessous des trames)

Le sens de l'envoi de la trame est défini à l'aide de la notation:
* C->S pour client vers serveur
* S->C pour serveur vers client

# Protocole
Les messages sont regroupées par groupes de fonctionnalité

## Message d'erreur

Le serveur peut envoyer au client un message d'erreur sous la forme suivante:

1. S->C "ERROR**:**_code d'erreur_**:**_message optionnel_"


### Code d'erreur

Les codes d'erreur suivants sont possible:

//TODO faire une liste des codes possible 


##Authentification

### Connexion

Le client se connecte au serveur pour la première fois. Le serveur fourni un jeton unique au client.

1. C->S "CONNECT**:**_pseudo_"
1. S->C "CONNECT**:**_jeton unique_"

### Déconnexion

Le client informe le serveur qu'il se déconnecte. Le client faisant la demande doit être celui qui à initié la connexion.

1. C->S "DISCONNECT**:**_jeton unique_"

### Ping

Le client peut émettre un ping sans effet au serveur. Cela permet de lui faire savoir qu'il est toujours présent, si il n'a pas fait d'autres communications récement.

1. C->S "PING**:**_jeton unique_"

## Autres commandes

Les commandes des autres module de l'application doivent passer par l'authentification et donc le client doit les encapsuler dans la trame suivante

1. C->S "COMMAND**:**_jeton unique_**:**_contenu de la commande_"

Le contenu de la commande est libre.

Voici les liens sur les commandes envoyable via cette méthode :

//TODO